---
name: claude-animation-skills
description: Makes code-generated reel animations for short-form vertical video, including line graphs, route maps, exploded views, low-poly scenes, Minecraft-style voxel builds, Kurzgesagt-style space explainers, Dan Koe-style line art, stick-figure explainers, and 3D cartoon explainer shorts. Use when the user asks for an animated reel built without footage or wants to create one of these animation styles.
license: MIT
---

# Claude Animation Skills

Source: https://github.com/artemnovitckii/claude-animation-skills

This bundle contains focused animation workflows for 9:16 reels. Quick 2D/3D skills render from compact JSON specifications; longer explainer engines use script, voice, timing, shots, and sound layers.

## Available Styles

- `graph`: animated line graph that counts up with the drawn curve.
- `minimalistic-graphics`: quiet black-and-white line art with climbing steps.
- `map-route`: 3D route map with ETA and destination cards.
- `breakdown`: 3D exploded product view with numbered labels.
- `minecraft`: Minecraft-style voxel cottage or custom block construction.
- `kurzgesagt`: flat-vector space/science visual using accurate planetary facts.
- `dan-koe`: minimal evolving line-art journey with symbolic motion.
- `stick-figure`: bright 30–45 second cartoon explainer with voice and caption timing.
- `low-poly`: low-poly 3D story scene.
- `zach-d-films`: 3D cartoon what-if explainer with impact effects and three.js.
- `zach-3d-films`: alias workflow for the `zach-d-films` style.

## General Workflow

1. Identify the requested visual style and reel format, normally 1080×1920 at 30 fps.
2. Gather real numbers or facts. Do not invent statistics or convert illustrative values into false claims.
3. Create a compact JSON specification or script project in the user's workspace.
4. Run the appropriate build script or engine.
5. Inspect contact sheets and final frames before handing off the MP4.
6. Preserve source scripts and specifications with generated outputs.

## Quick Skills

Quick skills such as `graph`, `minimalistic-graphics`, `map-route`, `breakdown`, `minecraft`, and `kurzgesagt` use GSAP or three.js, plus HyperFrames/Playwright rendering.

Typical entry point:

```bash
python3 <skill-folder>/build.py <spec.json>
```

Use `--snap <seconds>` for a quick still check before full rendering. Always verify the contact sheet: text fitting, labels, safe area, first/last frames, and clipping.

## Long-Form Engines

`stick-figure` and `zach-d-films` are reel projects rather than one-spec renders:

- Build a `script.json` and optional `captions.json`.
- Create or obtain voiceover and align every word to the reel timeline.
- Write shot code and transition cues.
- Mix music and synchronized sound effects.
- Render in parallel, inspect stills, and export the final MP4.

## Environment

- Requires FFmpeg and Node.js.
- Quick skills may use the shared GSAP/three.js/Playwright kit.
- 3D skills can require Python 3.9+ and WebGL; SwiftShader is an alternative for machines without a usable GPU.
- Long explainer engines may require downloaded speech/word-timing models and voice setup.
- Run shared setup scripts only after reviewing the destination and dependency requirements.

## Safety

- Keep claims traceable; label approximate estimates as estimates.
- Do not imitate living artists or performers so closely that the requested work impersonates them. Preserve style names as format references, not false endorsements.
- Obtain consent and rights for identifiable people and supplied voices.
- Do not present generated visuals as factual evidence, real footage, or real geographic/map data.
- Protect API tokens and private voice or source assets.
