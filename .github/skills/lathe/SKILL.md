---
name: lathe
description: Use when generating, extending, verifying, checking, tagging, shelving, or asking questions about hands-on technical tutorials with devenjarvis/lathe.
---

# Lathe Tutorial Generator

Source: https://github.com/devenjarvis/lathe

## Purpose

Use Lathe to generate rigorous, approachable, hands-on technical tutorials for a concrete topic and toolchain. Lathe is primarily model-agent-driven: the agent does the writing and verification, while the CLI and app manage tutorial storage and workflow state.

Tutorial work is grounded in research and exact repository/toolchain versions. It should produce real working artifacts, not generic summaries.

## Lathe Workflows

- `/lathe <topic>` — generate a new multi-part tutorial
- `/lathe-extend <slug>` — add a subsequent part
- `/lathe-verify <slug>` — verify that tutorial steps work and save evidence
- `/lathe-ask <slug> <part>` — answer a question about a stored tutorial part
- `/lathe-check <slug> <part>` — check learner code with a hint ladder
- `/lathe-tag <slug>` — add or update search tags
- `/lathe-shelf` — manage shelves and organization
- `/lathe-voice` — create or manage a writing voice
- `/lathe-work` — run the background worker loop

## Installation

Lathe itself requires Go for source builds and can be installed as an application or CLI.

From source:

```bash
git clone https://github.com/devenjarvis/lathe.git
cd lathe
go build -o lathe
go test ./...
```

Install the bundled agent skills:

```bash
lathe skills install --agent claude-code --user
lathe skills install --agent codex --user
lathe skills install --agent gemini --user
lathe skills install --agent all --user
```

Project-local installation can omit `--user`. Lathe supports Claude Code, Cursor, Codex, Gemini, opencode, Cline, Windsurf, and Antigravity. Existing skill files may be overwritten by the installer, so review or back up local customizations first.

## Generation Rules

Before writing, collect or infer:

1. The reader's experience level.
2. Any genuinely necessary scope clarification.
3. Exact repository and branch, if a repository is involved.
4. Exact language, framework, OS, and toolchain versions.
5. Authoritative sources and version-specific documentation.

Research first. Do not invent APIs or versions. Keep citations, state uncertainty with `[!UNVERIFIED]`, and verify all executable steps before presenting them as complete.

## State and Storage

Tutorials are normally stored under `~/.lathe/tutorials/<slug>/`. The CLI owns tutorial metadata and stored voice files; agents should use the documented Lathe commands and MCP tools rather than editing internal state directly.

Use `lathe store` only after the pre-store gate has state for the repository, versions, tags, and sources, or a justified opt-out. Pick a shelf unless the reader supplied one.

## Development

Key commands:

```bash
go build -o lathe
go test ./...
go vet ./...
mage check
```

Lathe skill sources live in `.claude/skills/*/SKILL.md`. Human-edited sources must not be replaced manually under `internal/skills/data/`; run `mage skills` and `mage check` to maintain generated parity.

## Safety

- Never claim tutorials have been verified unless verification evidence exists.
- Never claim a real person authored or endorsed the tutorial.
- Keep Lathe's app and CLI separated from model API billing: model work happens in the chosen coding agent.
- Preserve explicit user approval for commands or writes that can alter a workspace; read-only research and scratch verification should not modify the real tutorial workspace.
