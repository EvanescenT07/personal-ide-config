# Antigravity Agent Configuration

Templates and adapters for Google Antigravity global user configuration under `~/.gemini/` (`%USERPROFILE%\.gemini\` on Windows).

## Files & Host Targets

| Repo File | Host Target | Deployment Strategy |
| :--- | :--- | :--- |
| [`../../AGENTS.md`](../../AGENTS.md) | `~/.agents/AGENTS.md` <- `~/.gemini/GEMINI.md` | Deploy to `~/.agents/AGENTS.md` (resolve `${VAULT_ARTIFACTS}` locally) and symlink `~/.gemini/GEMINI.md -> ~/.agents/AGENTS.md`; ensure `~/.gemini/config/GEMINI.md` does not exist |
| [`GEMINI.md`](GEMINI.md) | Reference only | Pointer adapter inside repo to avoid duplicating `AGENTS.md` |
| [`config.template.json`](config.template.json) | `~/.gemini/config/config.json` | Manual merge only; never overwrite live `config.json` blindly |
| [`skills.json`](skills.json) | `~/.gemini/config/skills.json` | Copy and resolve `${HOME}` to your absolute user home path (mounts both `config/skills` and `~/.agents/skills`) |
| [`../mcp/mcp_config.json`](../mcp/mcp_config.json) | `~/.gemini/config/mcp_config.json` | Copy and supply local env vars (`CONTEXT7_API_KEY`, `STITCH_API_KEY`) |

## Skill Deduplication Note

Keep shared skills (`caveman`, `git-commit-report`, `reels-storyboard-architect`, `reverse-engineer-anything`) exclusively inside `~/.agents/skills/` and keep only Antigravity-specific standalone skills (such as `flutter-animating-apps` and `graphify`) inside `~/.gemini/config/skills/` so shadowed duplicates do not drift.

## Excluded Runtime & Machine State

The following files are intentionally excluded from version control and must never be committed:

- `antigravity_state.pbtxt`: Local onboarding flags, `installation_uuid`, and migration state.
- Live `~/.gemini/config/config.json`: Contains machine-specific `remoteControlHostname`, plugin `installedFrom` install metadata, and local project `read_file(...)` permission grants.
- `~/.gemini/config/projects/*.json`: Per-machine workspace paths, worktree URIs, and approval policies.
- OAuth credentials and plugin session tokens.
