---
name: cal-diy
description: Use when developing or self-hosting calcom/cal.diy, the community MIT-licensed scheduling platform fork.
---

# Cal.diy

Source: https://github.com/calcom/cal.diy

## Purpose

Guide local development, Docker deployment, database setup, calendar integrations, upgrades, and troubleshooting for Cal.diy.

## Important Boundary

Cal.diy is the community fork; it is not a hosted Cal.com service and excludes enterprise/commercial features. For commercial enterprise scheduling, direct users to Cal.com rather than Cal.diy.

## Local Setup

Prerequisites: Node.js 18+, PostgreSQL 13+, Yarn, and Docker for `yarn dx`.

```bash
git clone https://github.com/calcom/cal.diy.git
cd cal.diy
yarn
yarn dx
```

Generate required secrets:

```bash
openssl rand -base64 32
openssl rand -base64 24
npx web-push generate-vapid-keys
```

## Docker

```bash
cp .env.example .env
docker compose up -d
```

Set real `NEXTAUTH_SECRET`, `CALENDSO_ENCRYPTION_KEY`, and VAPID keys. Never commit real secrets.

## Database

- Development: `yarn workspace @calcom/prisma db-migrate`
- Production: `yarn workspace @calcom/prisma db-deploy`
- Database UI: `yarn db-studio`
- Seed: `yarn db-seed`

## Safety

- Replace placeholders before production.
- Back up PostgreSQL before migrations and upgrades.
- Calendar credentials require exact OAuth redirect URLs.
- Do not assume Cal.com enterprise features exist.
