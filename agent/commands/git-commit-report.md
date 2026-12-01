---
description: Generate standardized legacy Git commit report in docs/commit-report/commit-report-YYYY-MM.md across all local and remote branches
---

Generate a Git commit report matching the repository legacy format in `docs/commit-report/commit-report-YYYY-MM.md`.

Target / arguments: $ARGUMENTS

Execute Git commands via native `zsh`/`bash` on macOS/Linux, or `cmd.exe /c "..."` / `bash -c "..."` on Windows (never PowerShell):
1. Resolve author via `git config user.name` and `git config user.email` (fallback check `git --no-pager log --all -n 10 --format="%an <%ae>"` if 0 commits match); default period to 1st through last day of requested or current month (`YYYY-MM-01 00:00:00` to `YYYY-MM-LastDay 23:59:59`).
2. Extract commits using `git --no-pager log --all --author="<user.email>" --since="<YYYY-MM-01 00:00:00>" --until="<YYYY-MM-LastDay 23:59:59>" --format=fuller --decorate=full --date=iso` and cross-check non-tip branches with `git --no-pager branch -a --contains <hash> --format="%(refname:short)"`.
3. Deduplicate multi-branch hashes and cherry-picked/rebased copies (matching exact `AuthorDate` and normalized subject/message; keep 1 canonical hash preferring `CommitDate == AuthorDate`, else earliest `CommitDate`, and merge normalized branches into `Branches`).
4. Exclude `HEAD` / `origin/HEAD`, strip `refs/heads/`, `refs/remotes/origin/`, `origin/`, `remotes/origin/`, keep local branch names first, format `Date` from `AuthorDate` as `YYYY-MM-DD HH:mm`, classify types (`fix`, `feat`, `chore`, `ref`, `merge`), enforce DocuMark `; ` pointer hygiene (strip redundant prefixes and bullets, capitalize summary and each pointer item unless starting with backticked identifier, wrap code symbols/filenames in backticks, escape `|` as `\|`, clean UTF-8 `—`/`–`, no trailing `;`).
5. Save strictly to `docs/commit-report/commit-report-YYYY-MM.md` and do **not** create a duplicate copy in `artifacts/`.
