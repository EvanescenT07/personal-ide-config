---
name: git-commit-report
description: Generate standardized legacy Git commit reports in Markdown across all local and remote branches. Use when asked to generate monthly, weekly, or periodic commit reports matching the legacy format in docs/commit-report/commit-report-YYYY-MM.md, or when /git-commit-report is invoked.
---

# Git Commit Report Generator (Prompt-Driven)

Agent generates concise, standardized Markdown commit reports matching the repository legacy format (`docs/commit-report/commit-report-YYYY-MM.md`) using Git commands directly. No external scripts required.

## Scope & Triggers
- User asks: "generate commit report", "create commit docs", "list my commits this month", "monthly commit report", or invokes `/git-commit-report`.
- Target: Default current month (`YYYY-MM`) or user-specified range.

## Execution Workflow

Execute Git commands using native `zsh`/`bash` on macOS/Linux, or via `cmd.exe /c "..."` / `bash -c "..."` (Git Bash) on Windows. Never use PowerShell.

### 1. Resolve Target & Author
Run:
```bash
git config user.name
git config user.email
```
Period defaults to 1st through last day of requested or current month (`YYYY-MM-01 00:00:00` to `YYYY-MM-LastDay 23:59:59`, e.g., `2026-10-01 00:00` to `2026-10-31 23:59`). If zero commits match `<user.email>`, check recent commit emails via `git --no-pager log --all -n 10 --format="%an <%ae>"` before concluding no commits exist.

### 2. Extract Commits
Run a single Git log command with `--format=fuller` so both `AuthorDate` and `CommitDate` are printed for cherry-pick/rebase deduplication:
```bash
git --no-pager log --all --author="<user.email>" --since="<YYYY-MM-01 00:00:00>" --until="<YYYY-MM-LastDay 23:59:59>" --format=fuller --decorate=full --date=iso
```

Cross-check branch containment for non-tip commits:
```bash
git --no-pager branch -a --format="%(refname:short)"
git --no-pager branch -a --contains <hash> --format="%(refname:short)"
```

### 3. Normalize Data in Memory
- **Deduplicate Multi-Branch & Cherry-Picked Commits**:
  - Report each logical commit **once** (1 table row), never duplicated per branch.
  - Collapse exact commit hashes across branches via `git --no-pager branch -a --contains <hash> --format="%(refname:short)"`.
  - Collapse cherry-picked or rebased copies across branches when `AuthorDate` (exact timestamp) and normalized commit subject/message match: keep 1 canonical hash (preferring the original commit where `CommitDate == AuthorDate`, otherwise the earliest `CommitDate`) and merge all normalized branches containing any copy into its `Branches` column.
- **Branches**: Exclude symbolic `HEAD` and `origin/HEAD` entries. Strip prefixes `refs/heads/`, `refs/remotes/origin/`, `origin/`, `remotes/origin/`. Deduplicate. Keep local branch names first (e.g., `dev/phase_3, jenkins, bvt`).
- **Date**: Format `AuthorDate` as `YYYY-MM-DD HH:mm`.
- **Types**: Categorize by commit prefix:
  - `fix`: Bug fixes, patches
  - `feat`: Features, UI enhancements
  - `chore`: Cleanup, configs, dependencies, docs
  - `ref`: Refactoring
  - `merge`: Branch merges (`Merge branch ...`)
- **Subject Hygiene (DocuMark Pointer Rendering)**:
  - Keep `; ` (semicolon + space) as the canonical pointer separator so Markdown tables stay single-line and DocuMark splits `Subject` cells accurately into bullet pointers.
  - Strip redundant commit prefixes (`fix: `, `fix: - `, `feat: `, `feat: - `, `chore: `, `chore: - `, `ref: `, `ref: - `) and leading list bullets (`- `, `* `).
  - Join multi-line body bullets with `; `. Never leave a trailing `;` or `; ` at the end of a cell.
  - Capitalize the first letter of the summary and every `; `-separated pointer item (unless starting with a backticked identifier).
  - Wrap code symbols, filenames, and inline expressions in backticks (e.g., `GetAllPublic`, `HookConsumerWidget`) so any internal `;` stays inside inline code spans and does not split pointers.
  - Avoid raw unbackticked `;` mid-sentence inside prose (use `,`, `—`, or `:` instead, or split into separate pointer items).
  - Escape literal `|` characters as `\|` to preserve Markdown table columns.
  - Keep UTF-8 clean (`—` em dash, `–` en dash). No mojibake.

### 4. Output Markdown Format
Save report strictly to `docs/commit-report/commit-report-YYYY-MM.md`. Do **not** create a duplicate copy in `artifacts/`:

```markdown
# Commit Report — <MonthName> <Year>

Author: <Name> <<Email>>
Scope: all local and remote branches
Period: <YYYY-MM-01> 00:00 – <YYYY-MM-LastDay> 23:59 (author date)
Total commits: <N>

## Summary

| Type | Count |
| --- | --- |
| fix | <count> |
| feat | <count> |
| chore | <count> |
| ref | <count> |
| merge | <count> |
| **Total** | **<N>** |

Active branches touched: `branch1`, `branch2`, `branch3`.

## Commits

| # | Date | Hash | Type | Branches | Subject |
| --- | --- | --- | --- | --- | --- |
| 1 | YYYY-MM-DD HH:mm | `shortHash` | fix | dev/phase_3 | Capitalized summary; Capitalized pointer item referencing `SymbolName` |

## Notes

- Merge commits have no code diff of their own.
- Branch lists show containment at report time; one commit may be reachable from more branches than listed if branches diverged or were deleted.
- Identical commits cherry-picked or rebased across branches (matching author timestamp and message) are consolidated into a single row with merged branch names.
- Remote branch names are normalized (the `remotes/origin/` prefix is stripped and duplicates removed).
```
