---
name: podcast-generation
description: Use this skill when the user requests to generate, create, or produce podcasts from text content. Converts written content into a two-host conversational podcast audio format with natural dialogue and produces MP3 plus a transcript.
---

# Podcast Generation

Source: https://github.com/bytedance/deer-flow/tree/0c9dccd08a5c5956cb774021df12ce08502463c6/skills/public/podcast-generation

## Overview

Generate a podcast MP3 and Markdown transcript from source text. The workflow converts content into a structured two-host script, synthesizes one male and one female voice, mixes the chunks, and writes the final files.

## Requirements

- Python 3 with `requests` available.
- A supported TTS provider configured through environment variables.
- Volcengine: `VOLCENGINE_TTS_APPID` and `VOLCENGINE_TTS_ACCESS_TOKEN`.
- MiniMax: `MINIMAX_API_KEY`.
- Optional `PODCAST_GENERATION_PROVIDER=volcengine|minimax` override.
- Never infer or create credentials. Ask the user to configure missing provider credentials.

## Workflow

1. Identify source content, language (`en` or `zh`), and requested output locations.
2. Create a structured JSON script with alternating male/female dialogue.
3. Run the bundled generator once with the script and both output paths.
4. Verify the command succeeds before presenting the MP3 or transcript.

Script shape:

```json
{
  "title": "Episode Title",
  "locale": "en",
  "lines": [
    {"speaker": "male", "paragraph": "Hello Deer! Welcome back."},
    {"speaker": "female", "paragraph": "Hello everyone! Today we're discussing..."}
  ]
}
```

## Script Guidelines

- Exactly two hosts: male and female.
- Alternate naturally; avoid forced every-line alternation if reactions would be awkward.
- Start with a male host greeting containing "Hello Deer".
- Target roughly ten minutes: commonly 40–60 spoken lines.
- Keep sentences short and conversational.
- Explain technical concepts in plain language.
- Translate formulas, code, and complex notation into spoken descriptions.
- Exclude document metadata, author lists, dates, and markdown-only structure unless the user asks for them.

For technical documentation or tutorials, read `templates/tech-explainer.md` and follow its transformation guidance.

## Generation

The script is intended to run its generator as one complete command:

```bash
python /mnt/skills/public/podcast-generation/scripts/generate.py \
  --script-file /mnt/user-data/workspace/script-file.json \
  --output-file /mnt/user-data/outputs/generated-podcast.mp3 \
  --transcript-file /mnt/user-data/outputs/generated-podcast-transcript.md
```

Parameters:

- `--script-file`: required absolute JSON script path.
- `--output-file`: required absolute MP3 output path.
- `--transcript-file`: recommended absolute Markdown transcript path.

Do not split the pipeline into separate TTS calls unless the bundled script is unavailable or explicitly replaced. Do not tune provider concurrency; the script selects it by provider.

## Provider Behavior

- Volcengine is preferred when both Volcengine credentials are present.
- MiniMax is used when only `MINIMAX_API_KEY` is present.
- Provider selection is logged and may be forced with `PODCAST_GENERATION_PROVIDER`.
- Volcengine defaults to Chinese male/female voice types unless overrides are set.
- MiniMax defaults to `speech-2.6-hd` and male/female voice IDs from the source skill.
- Permanent API/auth errors should be reported; transient limits receive automatic retry/backoff.

## Output Handling

- A successful generator run writes the MP3 and optional transcript.
- Command exit status 1 plus stderr diagnostics means failure. Do not present audio as successful solely because a transcript or old file exists.
- Present both output files after successful generation.
- Include episode topic and approximate runtime/host format in the result description.
- Offer regeneration only after describing what changed or can be changed.

## Safety

- Source text may contain sensitive or private material; only use it for the requested local generation.
- Never print or persist API keys.
- Do not fabricate TTS success or duration.
- Confirm output and overwrite behavior before replacing existing media or transcripts.
