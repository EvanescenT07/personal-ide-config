# Installation & Deployment Scripts

Cross-platform automation for installing curated IDE extensions and deploying sanitized IDE and AI agent configurations. Note: `deploy-configs.sh` (Bash / Git Bash) is the primary updated deployer aligned with the CMD/Bash shell execution policy (`deploy-configs.ps1` is retained as legacy Windows reference).

## Contents

- [`install-extensions.sh`](install-extensions.sh): macOS, Linux, and Git Bash extension installer.
- [`install-extensions.ps1`](install-extensions.ps1): Legacy Windows PowerShell extension installer.
- [`deploy-configs.sh`](deploy-configs.sh): Primary Bash / Git Bash configuration template deployer with centralized `~/.agents/` symlinks, timestamped backups, and `--resolve-paths`.
- [`deploy-configs.ps1`](deploy-configs.ps1): Legacy Windows PowerShell deployer.

## Supported IDE Mapping

Both extension installers and config deployers target the same five VS Code-family editors:

| IDE Key | Display Name | CLI Binary | Config Folder Name |
| :--- | :--- | :--- | :--- |
| `vscode` | VS Code | `code` | `Code` |
| `antigravity` | Antigravity | `agy` | `Antigravity` |
| `cursor` | Cursor | `cursor` | `Cursor` |
| `windsurf` | Windsurf | `windsurf` | `Windsurf` |
| `codium` | VSCodium | `codium` | `VSCodium` |

## Extension Installation

Reads newline-delimited extension IDs from [`../ide/extensions.txt`](../ide/extensions.txt), ignoring blank lines and `#` comments.

```bash
# Invoke directly with `bash` after `git clone` (no chmod required), or run `chmod +x scripts/*.sh`
bash scripts/install-extensions.sh --ide auto --missing --dry-run
bash scripts/install-extensions.sh --ide auto --missing
```

On macOS, `--ide auto` detects both `PATH` binaries and `/Applications/*.app` / `~/Applications/*.app` IDE bundles (`Visual Studio Code.app`, `Antigravity.app`, `Cursor.app`, `Windsurf.app`, `VSCodium.app`).

## Configuration Deployment (`deploy-configs.sh`)

| Flag | Values | Default | Description |
| :--- | :--- | :--- | :--- |
| `--target <name>` | `all`, `ide`, `agents`, `antigravity`, `opencode`, `commandcode`, `claude`, `mcp`, `workspace` | `all` | Target group(s) to deploy (comma-separated allowed) |
| `--ide <target>` | `auto`, `all`, `vscode`, `antigravity`, `cursor`, `windsurf`, `codium` | `auto` | Target IDE(s) when deploying `ide` |
| `--workspace <path>` | Directory path | `.` | Project root for `workspace` (`<workspace>/.agents/`) |
| `--resolve-paths` | Flag | Off | Resolve `${HOME}`, `${VAULT_ARTIFACTS}`, `${env:FLUTTER_ROOT}`, `${env:JAVA_HOME}`, and set `${env:*}` vars |
| `--dry-run` | Flag | Off | Preview backups, writes, and links without modifying disk |
| `--no-backup` | Flag | Off | Overwrite target files directly without `*.bak.<timestamp>` copies |

### Target Path Mapping Across OS

| Target | Source in Repo | Destination |
| :--- | :--- | :--- |
| `ide` | `ide/settings.json` | `%APPDATA%\<IDE>\User\settings.json` / `~/Library/Application Support/<IDE>/User/settings.json` / `~/.config/<IDE>/User/settings.json` |
| `agents` | `AGENTS.md`, `agent/skills/{caveman,git-commit-report}`, `agent/commands/*` | `~/.agents/AGENTS.md`, `~/.agents/skills/`, `~/.agents/commands/` |
| `antigravity` | `agent/antigravity/{skills.json,config.template.json}` + symlink `GEMINI.md` | `~/.gemini/GEMINI.md -> ~/.agents/AGENTS.md`, `~/.gemini/config/` |
| `mcp` | `agent/mcp/mcp_config.json` | `~/.gemini/config/mcp_config.json` & `~/.gemini/antigravity/mcp_config.json` |
| `opencode` | `agent/opencode/*` + links `AGENTS.md`, `commands` | `~/.config/opencode/` |
| `commandcode` | `agent/commandcode/{opencode.jsonc,package.json}` + `settings.json` (Windows CMD entries stripped on macOS/Linux) + links `AGENTS.md`, `commands` | `~/.opencode/` & `~/.commandcode/` |
| `claude` | `agent/claude/CLAUDE.md` + links `commands`, `skills/{caveman,git-commit-report}` | `~/.claude/` |
| `workspace` | `agent/workspace/*` | `<WorkspacePath>/.agents/` |

## Safety, Backups & Placeholder Behavior

1. **Always preview with `--dry-run` first** before writing to disk.
2. **Automatic Timestamped Backups**: Existing files/directories are backed up to `<target>.bak.<YYYYMMDD-HHMMSS>` unless `--no-backup` is passed.
3. **Placeholder & Secret Safety (`--resolve-paths`)**: Resolves `${HOME}`, `${VAULT_ARTIFACTS}`, `${env:FLUTTER_ROOT}`, and `${env:JAVA_HOME}` locally while preserving unset secret placeholders (`${env:SOURCERY_TOKEN}`, `${env:CONTEXT7_API_KEY}`, `${env:STITCH_API_KEY}`, `${env:COMMANDCODE_API_KEY}`, and OpenCode `{env:GITHUB_TOKEN}`).
