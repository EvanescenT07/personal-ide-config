# CommandCode Configuration

Global CommandCode CLI and OpenCode-compatible provider templates targeting `~/.commandcode/` and `~/.opencode/` (`%USERPROFILE%\.commandcode\` and `%USERPROFILE%\.opencode\` on Windows).

## Files

| Repo File | Target Path | Purpose |
| :--- | :--- | :--- |
| [`opencode.jsonc`](opencode.jsonc) | `~/.opencode/opencode.jsonc` | Registers `commandcode` provider (`commandcode/gpt-4o`), shared `skills.paths`, `instructions`, and MCP servers (`context7`, `playwright`) |
| [`package.json`](package.json) | `~/.opencode/package.json` | Pins `@opencode-ai/plugin` (`1.18.12`) |
| [`settings.json`](settings.json) | `~/.commandcode/settings.json` | CommandCode CLI shell permissions (cross-platform Git + POSIX read-only allowlist; Windows CMD entries stripped automatically on macOS/Linux by `deploy-configs.sh`) |
| [`../../AGENTS.md`](../../AGENTS.md) | `~/.commandcode/AGENTS.md` & `~/.opencode/AGENTS.md` | Symlinked to `~/.agents/AGENTS.md` for centralized rules parity |
| [`../commands/`](../commands/README.md) | `~/.commandcode/commands/` & `~/.opencode/commands/` | Symlinked/junctioned to `~/.agents/commands/` (`/git-commit-report`, `/caveman`) |

## Setup Notes

1. Deploy files using `scripts/deploy-configs.sh --target agents,commandcode --resolve-paths` (or via [`../skills/ide-config-adapter/SKILL.md`](../skills/ide-config-adapter/SKILL.md)).
2. Resolve `${HOME}` inside `~/.opencode/opencode.jsonc` (`instructions` and `skills.paths`) to your forward-slash user home path if your runtime does not expand `${HOME}`.
3. Export `COMMANDCODE_API_KEY` in your shell environment before starting the client.
4. CommandCode (`cmdc`) auto-discovers `~/.agents/skills/`; link `flutter-animating-apps` and `graphify` from `~/.gemini/config/skills/` into `~/.commandcode/skills/` rather than duplicating copies.
5. Run `npm install` (or `bun install`) inside `~/.opencode/` if plugin dependencies are required locally.
