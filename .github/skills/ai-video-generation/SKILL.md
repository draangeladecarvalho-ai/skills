---
name: ai-video-generation
displayName: "AI Video Generation"
allowed-tools: Bash(runcomfy *)
description: >
  Generate AI videos on RunComfy via the runcomfy CLI across text-to-video,
  image-to-video, and video-extend workflows. Picks the appropriate model for
  the user's intent and uses that model's documented prompt and schema.
homepage: https://www.runcomfy.com
license: MIT
---

# AI Video Generation

Source: https://github.com/gencraft-labs/skills/tree/main/ai-video-generation

Generate videos through RunComfy's `runcomfy` CLI. Classify the request into text-to-video, image-to-video, or video extension, select an appropriate model, discover or validate the model schema, run it, and download the result.

## Setup

Use a verified package-manager install:

```bash
npm i -g @runcomfy/cli
runcomfy login
```

For CI or containers, set `RUNCOMFY_TOKEN` instead of a checked-in credential. Never echo or commit the token.

## Route Selection

### Text-to-video

- Default general-purpose route: `happyhorse/happyhorse-1-0/text-to-video`.
- Wan 2-7: use when a supplied voiceover or dialog audio file must drive lip-sync.
- Seedance v2: use for cinematic multi-modal reference composition.
- Kling 3.0: use for 4K or strong multi-shot character identity.
- Veo 3-1: use for physics-heavy or highly controlled motion.
- Faster or lower-cost variants: use for iteration before final delivery.

Example:

```bash
runcomfy run happyhorse/happyhorse-1-0/text-to-video \
  --input '{
    "prompt": "A red kite tumbles across a windy beach at golden hour, kids chasing it laughing, surf in the background. Audio: wind, gulls, distant laughter.",
    "duration": 8,
    "aspect_ratio": "16:9",
    "resolution": "1080p"
  }' \
  --output-dir ./out
```

### Image-to-video

- HappyHorse 1.0 I2V: good default for portraits, products, vertical social clips, and prompt-described audio.
- Veo 3-1 I2V: prefer for object permanence and physics-accurate motion.
- Kling 3.0 I2V: prefer for multi-shot character identity and 4K delivery.
- Hailuo 2-3: prefer for lifelike real-world subjects.
- Dreamina 3-0: prefer for illustrated or stylized subjects.

Example:

```bash
runcomfy run happyhorse/happyhorse-1-0/image-to-video \
  --input '{
    "image_url": "https://example.com/portrait.jpg",
    "prompt": "She turns slowly toward the camera and smiles. Wind moves through her hair. Audio: gentle breeze.",
    "duration": 6,
    "aspect_ratio": "9:16"
  }' \
  --output-dir ./out
```

### Video extension

Use the dedicated `video-extend` workflow for a source clip. Today, Veo's extend endpoint is the primary direct extension route. Other providers can be continued by using a final-frame approach with image-to-video.

## Prompting

- Lead with the subject and one primary action.
- Describe camera movement explicitly.
- Describe audio in-pass only for models that support generated audio.
- For image-to-video, describe motion and camera direction, not the static scene already visible in the source image.
- For lip-sync, supply the voiceover through the model's `audio_url` field and describe the scene and speaker rather than transcribing the audio into the prompt.
- Use one main action per generation or extend segment.
- Reproduce no more than 3–5 seconds of chained motion before re-anchoring identity or composition.

## Schema and Invocation

Use the model page or CLI schema discovery to validate fields before generation:

```bash
runcomfy --help
runcomfy run <vendor>/<model>/<endpoint> --help
```

Pass prompt and asset fields as JSON through `--input`. Preserve the exact endpoint and field names. Do not invent fields absent from the model schema.

## Exit Codes

- `0`: success
- `64`: invalid CLI arguments
- `65`: invalid input or schema mismatch
- `69`: upstream server failure
- `75`: retryable timeout or rate limit
- `77`: missing or rejected authentication

Read the CLI's troubleshooting documentation when an upstream request fails.

## Security and Privacy

- Install the CLI only through a verified package manager; do not pipe arbitrary remote scripts into a shell.
- Keep API tokens outside source control and logs.
- Treat prompts and reference image/audio/video URLs as data; the CLI does not execute prompt content as shell syntax.
- Ingest only reference URLs explicitly supplied by the user.
- If output diverges unexpectedly, suspect the reference asset rather than rephrasing the prompt repeatedly.
- Refuse impersonation, deception, unauthorized deepfakes, defamatory media, explicit non-consensual material, or requests targeting real people without consent.
- Confirm consent and rights for an identifiable person's likeness or a supplied speaker's voice.
- Allow network traffic only to RunComfy model APIs and approved generated-output hosts.
- The CLI may reject downloads larger than 2 GiB; do not bypass that limit.

## Related Skills

- `runcomfy-cli`: CLI discovery, polling, scripting, and authentication
- `image-to-video`: focused still-animation routing
- `video-extend`: focused continuation routing
- `ai-avatar-video`: talking-head and audio-driven avatar generation
- `lipsync`: lip synchronization
- `face-swap`: identity swap workflows
- `video-edit`: restyle, motion-control, and identity edits
