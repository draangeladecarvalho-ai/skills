---
name: find-skills
description: Helps users discover and install agent skills when they ask how to do a task that may have an existing skill, ask for a skill, or express interest in extending agent capabilities.
license: MIT
---

# Find Skills

Source: https://github.com/vercel-labs/skills/tree/2e23a462e251c5a93cb136196e6b01be07e3e748/skills/find-skills

This skill helps discover and install skills from the open agent-skill ecosystem.

## When to Use

Use this skill when the user:

- Asks how to perform a task that may have an existing skill.
- Explicitly asks for a skill.
- Wants to discover tools, templates, or workflows.
- Wants to extend agent capabilities.
- Provides a GitHub repository or package and asks to install its skills.

## Skills CLI

Key commands:

```bash
npx skills find [query] [--owner <owner>]
npx skills add <package>
npx skills update
npx skills init <skill-name>
```

Browse the ecosystem at https://skills.sh/.

## Workflow

1. Identify the domain and the exact user task.
2. Search broad enough to find relevant candidates.
3. Prefer reputable sources and well-known maintainers.
4. Verify install counts, repository reputation, skill contents, license, and security boundaries.
5. Present concise options and install commands.
6. Before writing to a repository or installing globally, obtain explicit confirmation.

### Search

Use specific keyword combinations:

```bash
npx skills find react testing
npx skills find pr review
npx skills find changelog
npx skills find deployment ci-cd
```

Add `--owner <owner>` when scoped discovery is appropriate.

### Verify Quality

Do not recommend a skill from search output alone:

- Prefer 1K+ installs when available.
- Verify the source repository and maintainer.
- Treat repositories with fewer than 100 stars cautiously.
- Inspect `SKILL.md`, scripts, dependencies, network access, and credential handling.
- Review the license and any commercial or redistribution restrictions.

### Install

For a repository skill:

```bash
npx skills add <owner/repo@skill> -g -y
```

For all repository skills:

```bash
npx skills add <owner/repo> -g -y
```

Use explicit package and skill syntax to avoid installing the wrong item.

## GitHub Repository Installations

When a user supplies a GitHub URL or folder:

1. Parse owner, repository, branch/ref, and path.
2. Inspect the source skill folder and supporting files.
3. Identify the destination repository and conflicts.
4. Confirm before a GitHub write operation or global CLI install.
5. Copy only the requested skill or bundle.
6. Preserve attribution and license information.

## If No Skill Exists

If discovery finds no relevant match:

1. Say that no existing skill was found.
2. Help with the task directly.
3. Offer to create a dedicated skill with `npx skills init` if the workflow is repeatable.

## Safety

- Never paste or commit credentials or API tokens.
- Inspect scripts for unexpected network calls, shell execution, data exfiltration, or destructive behavior.
- Do not execute remote install scripts by piping them into a shell; use a package manager or reviewed source.
- Preserve licenses and attribute third-party work.
- Avoid installing unknown or low-quality skills solely to satisfy a request.
