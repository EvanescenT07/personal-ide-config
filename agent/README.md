# AI Agent Configuration Suite

Cross-agent instructions, centralized skills/commands, MCP server definitions, provider templates, and workspace project rules derived from a single canonical baseline (`~/.agents/`).

## Canonical Rules

- [`../AGENTS.md`](../AGENTS.md): Canonical engineering rules (Sections 1–11) and workstation bootstrap protocol (Section 12). Deploy to `~/.agents/AGENTS.md` and symlink/import across all installed harnesses.

## Directory Overview

| Path | Purpose | Target Location on Host |
| :--- | :--- | :--- |
| [`../AGENTS.md`](../AGENTS.md) | Canonical rules, CMD/Bash policy, SOLID table, artifacts, verification, Caveman default | `~/.agents/AGENTS.md` |
| [`commands/`](commands/README.md) | Centralized slash commands (`/git-commit-report`, `/caveman`) | `~/.agents/commands/` (linked into harnesses) |
| [`mcp/`](mcp/README.md) | Shared stdio and HTTP MCP server templates | `~/.gemini/config/mcp_config.json`, `~/.gemini/antigravity/mcp_config.json` |
| [`antigravity/`](antigravity/README.md) | Antigravity adapter rules, sanitized plugin/permission template, and skills pointer | `~/.gemini/` (`GEMINI.md` symlinked) |
| [`opencode/`](opencode/README.md) | OpenCode provider/MCP configuration, rules summary, and plugin manifest | `~/.config/opencode/` (`AGENTS.md` & `commands` linked) |
| [`commandcode/`](commandcode/README.md) | CommandCode CLI permissions and OpenCode-compatible provider config | `~/.commandcode/` & `~/.opencode/` (`AGENTS.md` & `commands` linked) |
| [`claude/`](claude/README.md) | Claude Code `@`-import rules adapter and command/skill link notes | `~/.claude/` |
| [`skills/`](skills/README.md) | Lockfile, unified skills/plugins catalog, `caveman`, `git-commit-report`, and `ide-config-adapter` | `~/.agents/skills/` |
| [`workspace/`](workspace/README.md) | Reusable `.agents/` template for project repositories | `<project-root>/.agents/` |

## Adaptation & Deployment Workflow

1. **Automated Deployment:** Run `scripts/deploy-configs.sh --target all --resolve-paths` (macOS/Linux/Git Bash).
2. **AI-Driven Adaptation:** Point any coding agent at [`../AGENTS.md`](../AGENTS.md) and [`skills/ide-config-adapter/SKILL.md`](skills/ide-config-adapter/SKILL.md) so it inspects your host OS, installed IDEs, and SDK binaries via `cmd.exe /c` or Bash, then merges `ide/` and `agent/` templates without overwriting live secrets or machine-specific settings.
3. **Environment Secrets:** Export required tokens locally (`CONTEXT7_API_KEY`, `STITCH_API_KEY`, `GITHUB_TOKEN`, `COMMANDCODE_API_KEY`) rather than hardcoding secrets into repository files.
