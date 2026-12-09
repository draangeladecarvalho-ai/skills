---
name: bonus-aula-claude-code
description: Use for the Bravy School Claude Code examples that separate agents, skills, and tools for WhatsApp triage or financial DRE/DFC analysis.
---

# Bonus Aula Claude Code

Source: https://github.com/asv-digital/bonus-aula-claude-code

## Purpose

Guide setup and safe use of the two example Claude Code agents:

- **Ana**: reads a financial API and assembles DRE/DFC, cash flow, margins, trends, and action plans.
- **WhatsApp agent**: triages unread conversations, reads history, drafts replies, and optionally sends approved messages.

These examples demonstrate separation between an agent, a skill, and an API tool. Preserve that separation when adapting them.

## Repository Layout

- `ana-agente-financeira/agents/ana.md`
- `ana-agente-financeira/skills/conta-azul/`
- `agente-whatsapp/agents/whatsapp.md`
- `agente-whatsapp/skills/whatsapp/`
- `anotacoes-aula-claude-code.pdf`

## Claude Code Installation

Copy the complete skill and agent from the selected example:

```bash
cp -r ana-agente-financeira/agents/ana.md ~/.claude/agents/
cp -r ana-agente-financeira/skills/conta-azul ~/.claude/skills/
```

Or:

```bash
cp -r agente-whatsapp/agents/whatsapp.md ~/.claude/agents/
cp -r agente-whatsapp/skills/whatsapp ~/.claude/skills/
```

## Financial Agent

Configure credentials outside Git:

```bash
cp ~/.claude/skills/conta-azul/config.example.json ~/.claude/skills/conta-azul/config.json
node ~/.claude/skills/conta-azul/scripts/contaazul-cli.js auth
```

Use the CLI in this order: `auth`, `categorias`, then the period data required. Apply `dre-mapping.md` and `dfc-mapping.md`. Never invent missing financial values; report API or coverage failures.

Invoke Ana with `@ana` in Claude Code. It should read, analyze, and suggest changes, but require authorization before writes.

## WhatsApp Agent

Configure credentials outside Git:

```bash
cp ~/.claude/skills/whatsapp/config.example.json ~/.claude/skills/whatsapp/config.json
node ~/.claude/skills/whatsapp/scripts/whatsapp-cli.js nao-lidas
```

Useful read commands include `conversas`, `mensagens --chat <id>`, `contatos --busca`, `grupos`, and `anexos --chat <id>`.

Always read conversation history before drafting. Sending requires `--confirmado` and human approval.

## Safety

- Never commit or transmit `config.json`; it contains credentials.
- For WhatsApp, preserve confirmation, rate limits, and send logging. Do not convert it into bulk messaging.
- For financial systems, preserve read-only analysis until an explicit write approval is obtained.
- When adapting to another provider, change `config.json`, endpoint definitions, and category mappings—not the agent definition unnecessarily.
- Protect account, API, and customer data from logs and prompts.
