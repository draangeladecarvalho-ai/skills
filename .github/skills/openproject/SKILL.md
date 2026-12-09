---
name: openproject
description: Use when installing, developing, deploying, integrating, or troubleshooting OpenProject project management software.
---

# OpenProject

Source: https://github.com/opf/openproject

## Purpose

Guide OpenProject Community Edition setup, development containers, API use, operations, plugins, security, and upgrades.

## Key Features

Project and portfolio management, Gantt charts, agile boards, roadmaps, issues, time tracking, cost reports, meetings, wiki, and integrations.

## Development

Use the repository devcontainer tooling when possible. A minimal devcontainer can use:

```bash
docker compose --profile base up -d
docker compose exec openproject /bin/bash
```

Inside:

```bash
.devcontainer/update.sh
.devcontainer/start.sh
```

Access it at `http://openproject.localhost:3000`; initial development login is generally `admin:admin`.

## Operations

- Packaged and Docker installation guides are in `docs/installation-and-operations/`.
- Backups and upgrades are documented separately.
- APIv3 sources use `openapi-spec.yml`.
- Development environment details live in `.devcontainer/README.md`.

## Safety

- Enterprise features require appropriate licensing.
- Back up PostgreSQL and storage before upgrades.
- Report security issues through the private responsible-disclosure process in `docs/security-and-privacy/statement-on-security/README.md`.
- Devcontainer credentials are development-only.
