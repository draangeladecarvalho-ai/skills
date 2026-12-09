---
name: open-generative-ai
description: Use when developing or operating Anil-matcha/Open-Generative-AI, a Next.js/Electron image and video generation studio using cloud and local inference engines.
---

# Open Generative AI

Source: https://github.com/Anil-matcha/Open-Generative-AI

## Purpose

Guide setup, architecture, Muapi integration, image/video/audio/lipsync workflows, Electron builds, local inference, and troubleshooting.

## Setup

Clone submodules and build workspace packages:

```bash
git clone --recurse-submodules https://github.com/Anil-matcha/Open-Generative-AI.git
cd Open-Generative-AI
npm run setup
```

If already cloned:

```bash
git submodule update --init --recursive
npm run setup
```

Run one entry point:

```bash
npm run electron:dev
npm run dev
```

## Architecture

- `app/`: Next.js App Router
- `components/`: shell and API-key UI
- `packages/studio/`: shared studios and model catalog
- `electron/`: desktop main process
- Submodules: workflows and agent/design packages
- `project_knowledge.md`: architecture and known fixes

## API Pattern

1. Submit `POST /api/v1/{model-endpoint}`.
2. Poll `GET /api/v1/predictions/{request_id}/result` until completion.
3. Authenticate with `x-api-key`.
4. Upload files through `/api/v1/upload_file` before image/video-conditioned requests.

## Local Inference

- `sd.cpp` is bundled and supports CPU, Metal, CUDA, Vulkan, or ROCm depending on platform.
- Wan2GP is user-installed and may run locally or via a trusted MCP server.
- Set `OPEN_GENERATIVE_AI_LOCAL_AI_DIR` for external model storage.
- Local inference is desktop-only.

## Safety

- Never place real API keys in source or logs.
- Keep uploaded media and generation history private.
- Get consent before animating or recasting identifiable people.
- Use trusted networks for MCP endpoints; do not expose unauthenticated ports publicly.
- Build submodules before Docker or dev startup; unsigned desktop releases require platform-specific warnings.
