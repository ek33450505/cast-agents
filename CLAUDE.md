# cast-agents

Agent registry for CAST (Claude Agent Specialist Team).

## Install

```bash
bash install.sh
```

Installs the `cast-agents` CLI to PATH and creates `~/.claude/agents/core/` with 23 agent definitions.

## Test

```bash
bats tests/agents.bats
bats tests/install.bats
bats tests/cli.bats
```

(Skip `tests/bats/` — it's the BATS framework submodule.)

## Run

```bash
cast-agents <agent-name> [--list|--validate]
```

## What's here

- **agents/** — 23 markdown files, each a YAML frontmatter + prompt body. No compilation; consumed directly by Claude Code.
- **bin/cast-agents** — CLI tool to list, validate, or dispatch agent definitions.
- **install.sh** — Copies agents to `~/.claude/agents/core/` and registers CLI.

See README.md for architecture and agent list.
