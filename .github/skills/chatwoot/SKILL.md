---
name: chatwoot
description: Use when developing or deploying Chatwoot, an omni-channel customer support desk built with Ruby on Rails and Vue.
---

# Chatwoot

Source: https://github.com/chatwoot/chatwoot

## Purpose

Assist with Chatwoot deployment, customization, Rails/Vue development, integrations, omni-channel inboxes, APIs, automation, and troubleshooting.

## Repository Guidance

- Base branch is `develop`; use stable tags or `master` for production baseline work.
- Rails backend and Vue frontend.
- Deployment documentation: https://chatwoot.com/deploy
- Environment variables: https://www.chatwoot.com/docs/environment-variables
- Security reports follow `SECURITY.md`.

## Development and Testing

Use the repository's documented setup rather than inventing commands. For Playwright tests:

```bash
pnpm install
npx playwright install
cp .env.example .env
pnpm run playwright:run
pnpm run lint
```

## Safety

- Never expose database, mail, storage, webhook, channel, or AI credentials.
- Verify webhook signatures and channel provider settings.
- Use a staged or test environment before migration or bulk data imports.
- Review enterprise/license boundaries in a deployment before adding proprietary dependencies.
