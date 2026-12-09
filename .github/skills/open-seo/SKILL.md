---
name: open-seo
description: Use when developing or self-hosting every-app/open-seo, a DataForSEO-powered SEO suite with MCP and agent skills.
---

# OpenSEO

Source: https://github.com/every-app/open-seo

## Purpose

Guide OpenSEO keyword research, rank tracking, competitor and backlink analysis, audits, AI visibility, MCP setup, agent skills, and deployment.

## Setup

Supported paths:

- EveryApp CLI
- Docker/Compose
- Cloudflare Workers/Pages
- DataForSEO API key or compatible treg account

Docker:

```bash
docker compose up -d
```

Follow `docs/SELF_HOSTING_DOCKER.md` and keep credentials outside Git.

## MCP and Skills

Setup links are documented in `docs/` and `README.md` for ChatGPT, Codex, MCP clients, and agent skills.

The repository includes a simple issue-description skill:

```bash
npx skills add every-app/open-seo --skill simple-issue-description
```

## Development

See `docs/LOCAL_DEVELOPMENT.md` and maintainer rules in `docs/maintainers/README.md`.

## Safety

- Never expose DataForSEO credentials or account secrets.
- Cloudflare and Docker deployments require separate sign-in or network-control choices.
- Stripe Projects provider changes require separate signing/API credentials and reviewed deployment.
- Use API costs intentionally: DataForSEO usage is billed directly.
