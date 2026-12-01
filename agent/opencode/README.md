# OpenCode Configuration

Global OpenCode CLI/IDE configuration templates targeting `~/.config/opencode/` (`%USERPROFILE%\.config\opencode\` on Windows).

## Files

| Repo File | Target Path | Purpose |
| :--- | :--- | :--- |
| [`opencode.jsonc`](opencode.jsonc) | `~/.config/opencode/opencode.jsonc` | Default model (`interpreter/sonnet-4.5`), shared `skills.paths`, `instructions` (`git-commit-report/RULE.md`, `antislop.md`), and MCP servers (`github`, `rea`) |
| [`../../AGENTS.md`](../../AGENTS.md) | `~/.config/opencode/AGENTS.md` | Symlinked to `~/.agents/AGENTS.md` so OpenCode auto-loads canonical rules (Sections 1–12) |
| [`../commands/`](../commands/README.md) | `~/.config/opencode/commands/` | Symlinked/junctioned to `~/.agents/commands/` (`/git-commit-report`, `/caveman`) |
| [`rules.md`](rules.md) | Reference / fallback | Concise summary synced with `AGENTS.md` |
| [`package.json`](package.json) | `~/.config/opencode/package.json` | Pins `@opencode-ai/plugin` (`1.18.5`) |

## Setup Notes

1. Deploy files using `scripts/deploy-configs.sh --target agents,opencode --resolve-paths` (or follow [`../skills/ide-config-adapter/SKILL.md`](../skills/ide-config-adapter/SKILL.md) on Windows CMD/Bash).
2. Resolve `${HOME}` placeholders in `~/.config/opencode/opencode.jsonc` to forward-slash absolute paths if your OpenCode build does not expand `${HOME}` automatically.
3. Export `GITHUB_TOKEN` in your shell environment so `mcp.github` resolves `{env:GITHUB_TOKEN}` at runtime.
4. Run `npm install` (or `bun install`) inside `~/.config/opencode/` if OpenCode plugins need local package resolution.
5. On Windows, if `mcp.rea` fails to spawn via bare `"npx"`, replace `"command"` in your local `~/.config/opencode/opencode.jsonc` with `["cmd.exe", "/d", "/c", "npx", "-y", "rea-agents@6.8.0", "mcp"]`.
