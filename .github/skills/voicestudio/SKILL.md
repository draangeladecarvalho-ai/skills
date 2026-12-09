---
name: voicestudio
description: Use for VoiceStudio voice cloning, dubbing, transcription, TTS, local-model management, MCP/API integration, installation, or repository maintenance.
---

# VoiceStudio

Source: https://github.com/debpalash/VoiceStudio

## Purpose

Guide VoiceStudio installation, audio workflows, local and remote backends, Electron development, Docker, model management, and responsible use.

## Get Started

Desktop installers and source setup are documented in `README.md` and `docs/install/`.

From source:

```bash
git clone https://github.com/debpalash/VoiceStudio.git
cd VoiceStudio
bun run dev
```

Use `bun run setup:api` when only rebuilding the Python API environment.

## Docker

Run CPU locally and use the printed API key:

```bash
export OMNIVOICE_API_KEY="$(openssl rand -hex 32)"
docker run -d --name omnivoice \
  -p 127.0.0.1:3900:3900 \
  -e OMNIVOICE_API_KEY \
  -e OMNIVOICE_DATA_DIR=/app/omnivoice_data \
  -v omnivoice-data:/app/omnivoice_data \
  ghcr.io/debpalash/voicestudio:stable
```

## Integrations

- Local speech API
- MCP
- CLI scripts
- reusable recipes
- watch folders
- custom ASR shims

## Model and Licence Safety

- Obtain explicit consent for voice cloning and likeness use.
- Never assist unauthorized impersonation, fraud, scams, or deceptive audio.
- Model weights and generated output can have licences distinct from the AGPL-3.0 application.
- Pro/Cloud services are optional and separate from the free local AGPL app.
