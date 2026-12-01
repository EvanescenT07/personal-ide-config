# Rule: Git Commit Report (Legacy Format)

When the user asks to generate a commit report, list monthly commits, or document Git commits (or runs `/git-commit-report`):

1. **Get user and range** (use native `zsh`/`bash` on macOS/Linux, or `cmd.exe /c "..."` / `bash -c "..."` on Windows; never PowerShell):
   - Author: `git config user.name` and `git config user.email` (if 0 commits match `<user.email>`, check `git --no-pager log --all -n 10 --format="%an <%ae>"`).
   - Date range: Default requested or current month (`YYYY-MM-01 00:00:00` to `YYYY-MM-LastDay 23:59:59`).

2. **Query Git directly** (`--format=fuller` provides both `AuthorDate` and `CommitDate`):
   ```bash
   git --no-pager log --all --author="<user.email>" --since="<YYYY-MM-01 00:00:00>" --until="<YYYY-MM-LastDay 23:59:59>" --format=fuller --decorate=full --date=iso
   ```
   Cross-check non-tip branch containment:
   ```bash
   git --no-pager branch -a --format="%(refname:short)"
   git --no-pager branch -a --contains <hash> --format="%(refname:short)"
   ```

3. **Normalize data & Subject pointer hygiene**:
   - **Deduplicate Multi-Branch & Cherry-Picked Commits**: Emit strictly **1 table row** per logical commit. Collapse exact hashes (`git --no-pager branch -a --contains <hash> --format="%(refname:short)"`) and cherry-picked/rebased copies sharing exact `AuthorDate` and normalized message across branches: keep 1 canonical hash (preferring `CommitDate == AuthorDate`, else earliest `CommitDate`) and merge all normalized branches into `Branches`.
   - **Branches**: Exclude symbolic `HEAD` and `origin/HEAD`. Strip `refs/heads/`, `refs/remotes/origin/`, `origin/`, `remotes/origin/`. Deduplicate; keep local branch names first.
   - **Date**: Format `AuthorDate` as `YYYY-MM-DD HH:mm`.
   - **Types**: `fix`, `feat`, `chore`, `ref`, `merge` (include `ref` in `## Summary`).
   - **Subject (`; ` separator for DocuMark pointer rendering)**:
     - Keep `; ` as canonical pointer separator; join multi-line body items with `; `; leave no trailing `;` or `; `.
     - Strip redundant commit prefixes (`fix: `, `fix: - `, `feat: `, `feat: - `, `chore: `, `chore: - `, `ref: `, `ref: - `) and leading list bullets (`- `, `* `).
     - Capitalize the summary and every `; `-separated pointer item (unless starting with a backticked identifier).
     - Wrap code symbols, filenames, and expressions in backticks so internal `;` stay inside inline code; avoid raw unbackticked `;` mid-sentence.
     - Escape literal `|` as `\|`; keep UTF-8 clean (`—` em dash, `–` en dash).

4. **Output format** (write strictly to `docs/commit-report/commit-report-YYYY-MM.md`; do **not** create a duplicate copy in `artifacts/`):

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
