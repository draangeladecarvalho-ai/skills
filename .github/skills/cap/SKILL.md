---
name: cap
description: Use when installing, developing, recording, editing, exporting, uploading, or automating Cap screen recordings and its desktop, web, CLI, and Rust crates.
---

# Cap

Source: https://github.com/CapSoftware/Cap

## Purpose

Guide Cap development, self-hosting, local capture, CLI automation, exports, and deployments.

## Setup

- Requirements: Node.js 24+, Bun 1.4.4, Rust/rustup, Docker.
- `bun install`
- `bun run env-setup`
- `bun run cap-setup`
- `bun run dev` for the full stack; `bun run dev:web` for web only; `bun run dev:desktop` for desktop.

## Key Areas

- `apps/desktop-gpui`: native Rust/GPUI desktop app.
- `apps/web`: Next.js dashboard, sharing, APIs, and auth.
- `apps/cli`: JSON/NDJSON automation interface.
- `crates/*`: capture, encoding, rendering, export, and platform media.
- `apps/media-server`: media processing.

## Agent Workflow

Prefer machine-readable CLI output:

```bash
cap doctor --json
cap targets --json
cap record start --screen <id> --detach --json
cap record stop --id <recordingId> --json
cap project validate <path.cap> --json
cap export <path.cap> --output out.mp4 --json
cap upload out.mp4 --json
```

For one target, install CLI/MCP integration with `cap agents install --target <codex|claude|cursor> --component all --dry-run --json`, then repeat with `--yes --json` after review.

## Safety

- Protect recording secrets and public share links.
- Self-host production with public URLs and replaced default secrets.
- Treat low-disk and capture-failure events as incomplete or stopped recordings.
- `analytics:setup` can remove Tinybird resources outside configuration; use only against the intended workspace.
