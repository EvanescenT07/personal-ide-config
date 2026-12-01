# Shared Slash Commands (`~/.agents/commands/`)

Centralized Markdown slash commands shared across OpenCode (`~/.config/opencode/commands`), CommandCode (`~/.commandcode/commands` and `~/.opencode/commands`), and Claude Code (`~/.claude/commands`) via directory symlinks or junctions.

## Commands

- [`git-commit-report.md`](git-commit-report.md): `/git-commit-report` — generates `docs/commit-report/commit-report-YYYY-MM.md` with multi-branch and cherry-pick deduplication, DocuMark `; ` pointer hygiene, and OS-aware `zsh`/`bash` (macOS/Linux) or `cmd.exe /c` / Git Bash (Windows) execution.
- [`caveman.md`](caveman.md): `/caveman` — activates or switches caveman response intensity (`lite`, `full`, `ultra`, `wenyan-lite`, `wenyan-full`, `wenyan-ultra`).

Note: Antigravity exposes `/git-commit-report` and `/caveman` automatically from the corresponding `SKILL.md` directories under `~/.agents/skills/`.
