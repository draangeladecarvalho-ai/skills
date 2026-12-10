---
name: web-artifacts-builder
description: Create polished, multi-component React artifacts using Vite, Tailwind CSS, and shadcn/ui, then bundle them into a single HTML file. Use when building a substantial frontend artifact for a Claude conversation.
---

# Web Artifacts Builder

Build a polished, self-contained frontend artifact with React, TypeScript, Vite, Tailwind CSS, and shadcn/ui.

## Setup and workflow

The upstream skill supplies project scaffolding and bundling scripts plus a shadcn component archive. The binary archive cannot be represented in this repository's text-file installer, so retrieve the pinned upstream bundle before running those scripts:

```bash
git clone --depth 1 https://github.com/anthropics/skills.git /tmp/anthropic-skills
cp -R /tmp/anthropic-skills/skills/web-artifacts-builder/scripts ./web-artifacts-builder-scripts
```

Run the upstream initializer with Node.js 18+ and pnpm available (the initializer can install pnpm if absent):

```bash
bash ./web-artifacts-builder-scripts/init-artifact.sh <project-name>
cd <project-name>
```

Implement the requested artifact in the generated project. For a single-file deliverable, ensure the project root has `index.html`, then bundle it:

```bash
bash ../web-artifacts-builder-scripts/bundle-artifact.sh
```

The bundle is `bundle.html`; share that file with the user. Test or visualize only when requested or needed.

## Design guidance

Avoid generic AI-generated styling: do not default to centered layouts, purple gradients, uniformly rounded corners, or the Inter font. Choose a visual system that fits the artifact's subject and make the result responsive and usable.

## Upstream source

This skill is based on Anthropic's `skills/web-artifacts-builder`, pinned to commit `c82f95bc9d46711013adb11f692bcd915f559ce0`. The upstream directory contains `SKILL.md`, `LICENSE.txt`, and the `scripts/` directory, including the component archive. See https://github.com/anthropics/skills/tree/c82f95bc9d46711013adb11f692bcd915f559ce0/skills/web-artifacts-builder.
