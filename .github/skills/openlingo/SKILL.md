---
name: openlingo
description: Use when installing, developing, debugging, or deploying pretzelai/openlingo, an AI language-learning platform built with Next.js, PostgreSQL, and Bun.
---

# OpenLingo

Source: https://github.com/pretzelai/openlingo

## Purpose

Help users run, customize, or develop OpenLingo: an AI tutor platform with conversations, interactive exercises, SM-2 flashcards, translated article reading, TTS/STT, and multilingual course content.

## Tech Stack

- Next.js 16 and React 19
- TypeScript 5
- Bun
- PostgreSQL 16 with Drizzle ORM
- Better Auth
- Vercel AI SDK 6
- OpenAI, Anthropic, or Google as LLM providers
- Optional Cloudflare R2 and Turnstile, Resend, Slack, and Exa integrations

## Local Setup

Prerequisites:

- Bun
- Docker for PostgreSQL
- At least one AI provider API key

```bash
git clone https://github.com/pretzelai/openlingo.git
cd openlingo
bun install
cp example.env.local .env.local
bun run db:up
bun run db:migrate
bun run db:seed
bun run dev
```

Review and replace every placeholder credential in `.env.local`. Never commit `.env.local` or embed provider credentials in code or prompts.

Important environment categories:

- `DATABASE_URL`
- `BETTER_AUTH_SECRET` and `BETTER_AUTH_BASE_URL`
- `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, or `GOOGLE_AI_API_KEY`
- Optional `LLM_PROXY_URL` and `LLM_PROXY_API_KEY`
- Optional Resend, Slack, Turnstile, R2, and Exa settings

## Core Features

- AI tutor memory and conversational learning
- SM-2 spaced repetition flashcards
- Nine exercise types: multiple choice, translation, fill-in-the-blank, matching, listening, speaking, writing, flashcards, and word bank
- Markdown/YAML lesson units
- Web article extraction and translated reading
- OpenAI TTS and Whisper STT
- Languages include German, French, Spanish, Italian, Portuguese, Russian, Arabic, Hindi, Korean, Chinese, Japanese, and English

## Development Guidance

Use the package scripts for common operations:

```bash
bun run dev
bun run build
bun run lint
bun run db:generate
bun run db:migrate
bun run db:push
bun run db:seed
bun run db:studio
bun run db:reset
```

When changing database models or migrations:

1. Update the Drizzle schema.
2. Generate migrations.
3. Apply and inspect them against a disposable database.
4. Re-seed or reset only when local data loss is acceptable.

When changing AI tutor tools, preserve clear boundaries among memory, SRS, exercise rendering, unit creation, article reading, language switching, and external search.

## Repository Variants

- The Next.js app at the repository root is the primary implementation.
- `refactor_cloudflare/` contains a Vite and Cloudflare Workers migration preview.
- `refactor_rust/` contains a Vite React frontend and Rust/Axum backend rewrite target.
- Treat variant directories as independent migration experiments unless the user's task explicitly targets one of them.

For Cloudflare preview work, read `refactor_cloudflare/README.md` and set real production bindings/secrets before deployment. For the Rust rewrite, use `refactor_rust/README.md` and `bash refactor_rust/dev.sh` for local development.

## Safety

- Do not use example or test credentials as production secrets.
- Keep provider, database, R2, Turnstile, and webhook credentials outside Git.
- Database reset/nuke commands are destructive to local data.
- Deploying the Cloudflare or Rust variants requires a reviewed environment and production database configuration.
