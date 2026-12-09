---
name: appflowy
description: Use when developing or deploying AppFlowy, the Flutter and Rust open-source collaborative workspace and Notion alternative.
---

# AppFlowy

Source: https://github.com/AppFlowy-IO/AppFlowy

## Purpose

Guide AppFlowy desktop/mobile/self-hosted development, Flutter frontend, Rust backend, data privacy, plugins, translations, and contribution workflows.

## Architecture

- `frontend/appflowy_flutter`: Flutter frontend
- Rust SDK/backend components
- Desktop platforms: Linux, macOS, Windows
- Mobile: Android and iOS
- Databases, documents, tasks, wikis, comments, and AI features

## Development

Use the official OS-specific documentation at https://docs.appflowy.io/docs/documentation/appflowy/from-source.

Start in `frontend/appflowy_flutter/README.md` for frontend setup and architecture conventions.

## Contributing

- Fork and create a focused branch.
- Submit feature requests or bugs through repository templates.
- Follow naming, style, testing, and localization conventions.
- Android builds require Android NDK and Cargo NDK configuration.

## Safety

- Understand AGPLv3 obligations when redistributing or offering network services.
- Keep workspace data and AI credentials private.
- Preserve data migration and backup plans for self-hosted deployments.
