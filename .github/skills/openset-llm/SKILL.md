---
name: openset-llm
description: Use when installing or operating opensetlabs/openset-llm for CPU-only local LLM inference on Linux or WSL2.
---

# OpenSet LLM

Source: https://github.com/opensetlabs/openset-llm

## Purpose

Assist with CPU-only local LLM inference, installation, hardware checks, server operation, Docker usage, and API integration.

## Requirements

- Linux or WSL2, x86-64, preferably glibc 2.35+ for prebuilt binaries.
- 8 GB RAM minimum and roughly 15 GB free disk during installation.
- AVX-512 provides the fastest path; AVX2 CPUs use the 256-bit kernels.
- Apple Silicon and Intel Macs are not supported by `install.sh`; use a suitable upstream Metal build on Apple Silicon.

## Quick Start

```sh
curl -fsSL https://raw.githubusercontent.com/opensetlabs/openset-llm/main/get.sh | bash
openset-llm
```

For source installation:

```sh
git clone https://github.com/opensetlabs/openset-llm
cd openset-llm
./install.sh
./serve
```

Before installation, check compatibility with `./install.sh --check`.

## Operations

- `./serve --no-webui` serves the OpenAI-compatible API only.
- `./serve --multi 4` handles four concurrent streams but changes memory and context behavior.
- `./serve --no-spec` is useful for less memory, especially with LoRA adapters or larger contexts.
- Docker: `docker run --rm -p 127.0.0.1:8080:8080 -v openset-llm-models:/data/models ghcr.io/opensetlabs/openset-llm`

## Safety

- Do not install or start it on systems below 8 GB RAM or without enough disk; the installer may refuse or the server may OOM.
- The chat/API is unauthenticated on exposed interfaces; bind to loopback unless external access is intentionally secured.
- The model download is several gigabytes and may take substantial time and bandwidth.
