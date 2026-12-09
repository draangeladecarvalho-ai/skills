---
name: ecc
description: Use when installing, configuring, navigating, or troubleshooting affaan-m/ECC agent-harness skills, workflows, hooks, agents, commands, memory, security, or multi-harness setups.
---

# ECC Agent Harness

Source: https://github.com/affaan-m/ECC

## Purpose

Assist with ECC's agent-harness workflows across Claude Code, Codex, OpenCode, Cursor, Gemini, Zed, Kimi Code, and other supported targets. ECC provides skills, agents, commands, hooks, rules, memory, continuous learning, and security tooling.

ECC changes quickly. Prefer the repository's live files and managed installers over remembered catalog counts or copied examples.

## Canonical Entry Points

- `README.md` — positioning and installation paths
- `skills/*/SKILL.md` — reusable workflows
- `agents/*.md` — specialized subagents
- `commands/*.md` — maintained command compatibility shims
- `rules/` — opt-in language and framework standards
- `hooks/` and `scripts/hooks/` — runtime behavior and safety gates
- `manifests/` — profiles and install components
- `scripts/install-plan.js` and `scripts/install-apply.js` — managed profile and component installation
- `scripts/ecc.js doctor|repair|uninstall` — managed-state inspection and recovery

## Discovery

Inside an ECC checkout:

```bash
node scripts/ci/catalog.js --json
find skills -maxdepth 2 -name SKILL.md | sort
find commands -maxdepth 1 -name '*.md' | sort
find agents -maxdepth 1 -name '*.md' | sort
node scripts/install-plan.js --list-profiles
node scripts/install-plan.js --list-components --json
```

Prefer skills as the primary workflow surface. Use commands only for maintained compatibility or explicit slash-command workflows. Mention agents when delegated review or specialized roles are useful.

## Installation

ECC requires Node.js 18+ for the universal package. For Claude Code, guided setup is:

```bash
npx ecc-universal@2.2.3 setup
```

For one reviewed flow across supported harnesses:

```bash
npx ecc-universal@2.2.3 install --guided
```

Preview managed installs before writing:

```bash
node scripts/install-plan.js --profile minimal --target claude --json
node scripts/install-apply.js --profile minimal --target claude --dry-run
```

Install explicit skills:

```bash
node scripts/install-plan.js --skills tdd-workflow,security-review --target claude --json
node scripts/install-apply.js --skills tdd-workflow,security-review --target claude --dry-run
```

Choose one install method per harness. Do not stack plugin/native installs with full manual installs. ECC warns that duplicate installs can duplicate skills, commands, and hooks.

## Hooks and Safety

- Review any hook profile before enabling it.
- Managed installers should be used instead of manually copying `hooks/hooks.json` into Claude settings.
- Claude plugin hooks are plugin-managed; do not duplicate them in `settings.json`.
- The universal package may expose security and MCP tooling, but MCP servers should be explicitly selected rather than assumed.
- Never present a stale skill or command as available until its file and target manifest are present.

## Maintenance and Troubleshooting

```bash
node scripts/ecc.js list-installed
node scripts/ecc.js doctor
node scripts/ecc.js repair
node scripts/ecc.js uninstall --dry-run
```

For source-checkout setup, inspect install support for the exact harness:

```bash
./install.sh --profile minimal --target claude
```

Use Windows PowerShell with `.[<string>` or `pwsh -File install.ps1` only where ECC documents it. Prefer package or native managed paths unless the user explicitly chooses a source checkout.
