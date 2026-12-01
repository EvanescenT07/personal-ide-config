# Claude Code Configuration

Global Claude Code adapter targeting `~/.claude/` (`%USERPROFILE%\.claude\` on Windows).

## Files & Links

| Repo File | Host Target | Purpose |
| :--- | :--- | :--- |
| [`CLAUDE.md`](CLAUDE.md) | `~/.claude/CLAUDE.md` | Imports `~/.agents/AGENTS.md`, `git-commit-report/RULE.md`, and `antislop.md` via `@` includes (resolve `${HOME}` locally) while keeping the `/graphify` trigger |
| [`../commands/`](../commands/README.md) | `~/.claude/commands/` | Symlinked/junctioned to `~/.agents/commands/` (`/git-commit-report`, `/caveman`) |
| `skills/` | `~/.claude/skills/` | Link `git-commit-report` and `caveman` to `~/.agents/skills/*`, and `graphify` to `~/.gemini/config/skills/graphify` |
