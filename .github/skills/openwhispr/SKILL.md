---
name: openwhispr
description: Use when installing, developing, configuring, or troubleshooting OpenWhispr voice dictation, transcription, meetings, notes, or MCP integrations.
---

# OpenWhispr

Source: https://github.com/OpenWhispr/openwhispr

## Purpose

Assist with privacy-first cross-platform voice dictation, local/cloud transcription, meeting transcription, notes, AI assistants, MCP, and model registry work.

## Quick Start

Prerequisites: Node.js 24+.

```bash
git clone https://github.com/OpenWhispr/openwhispr.git
cd openwhispr
npm install
npm run dev
```

Desktop app is at the root; the Expo mobile app is in `openwhispr-mobile/` and has separate setup.

## Platforms

- macOS, Windows, Linux desktop installers
- Local or self-hosted API transcription
- Cloud providers or bring-your-own API keys
- Optional MCP and public API integrations

## Model Registry

- Registry data lives in `model-registry/registry/`.
- Generated desktop copy lives in `src/models/` and must remain synchronized with `npm run model-registry:sync`.
- CI validates schemas, compatibility readers, artifacts, hashes, and publication.
- Never delete retired models; add replacements and retire old IDs.

## Safety

- Obtain consent before cloning voices or processing identifiable speakers.
- Keep API keys and cloud credentials outside source and logs.
- Prefer local processing for private recordings.
- Review model licences and download hashes before enabling engines.
