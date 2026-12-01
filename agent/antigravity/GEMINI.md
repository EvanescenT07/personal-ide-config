# Antigravity Global Rules Adapter

Canonical global engineering rules live in [`../../AGENTS.md`](../../AGENTS.md).

## Deployment Note

- Do **not** maintain a duplicate copy of Sections 1–12 in this file.
- Deploy root `AGENTS.md` to `${HOME}/.agents/AGENTS.md` (resolving `${VAULT_ARTIFACTS}` per workstation), then symlink `${HOME}/.gemini/GEMINI.md` -> `${HOME}/.agents/AGENTS.md` (single Parent Legacy file).
- Ensure `${HOME}/.gemini/config/GEMINI.md` and `${HOME}/GEMINI.md` do **not** exist so Antigravity never double-loads global rules.
- `scripts/deploy-configs.sh` automates deploying `AGENTS.md` to `~/.agents/AGENTS.md` and linking `~/.gemini/GEMINI.md`.

## Active Policy Summary (Synced with `AGENTS.md`)

1. Read-only inspection first; never mutate repository files or run destructive commands without explicit user confirmation. Use native `zsh`/`bash` on macOS/Linux and `cmd.exe /c` or Git Bash on Windows (PowerShell strictly blocked).
2. Senior pair-programming critique; reject flawed assumptions and propose cleaner alternatives.
3. Three-step legacy refactoring: readable, maintainable, flexible.
4. SOLID (with enforcement table and review checklist), KISS, YAGNI, DRY; eliminate STUPID anti-patterns; descriptive English naming.
5. Narrow exception catches with structured logging; never swallow errors.
6. English source code and localization decoupling.
7. Proactive Context7 MCP documentation lookups.
8. Anti-slop quality gate for code, UI, and prose (zero filler comments).
9. Session artifacts in `<project-root>/artifacts/` (`.gitignore`-tracked) or `${VAULT_ARTIFACTS}/` fallback, named `T-{num}-{YYYY-MM-DD-HHmm}-{context}.md`; do not duplicate skill-owned outputs (`/git-commit-report`).
10. Mandatory Markdown verification table at task end (evidence-only reporting).
11. Caveman terse communication mode active by default (with auto-clarity override and `/caveman` skill).
12. Host config adaptation via [`../skills/ide-config-adapter/SKILL.md`](../skills/ide-config-adapter/SKILL.md).
