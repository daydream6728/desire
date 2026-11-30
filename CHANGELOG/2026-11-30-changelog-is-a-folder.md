**The changelog is a folder, one date-prefixed file per entry** (`CHANGELOG/`, `AGENTS.md`,
`.agents/skills/rules-edit/`, `.github/lint.py`, `template/memory/.claude/hooks/session-start.sh`)
— each entry is `CHANGELOG/YYYY-MM-DD-<slug>.md`, and a rules pull request adds its own file and
edits no other. `CHANGELOG.md`'s history is split into those files word for word, and each
`## YYYY-MM-DD` heading became the date in its entries' file names. `rules_diff.py` reads an entry as an added
file dated the last commit's day whose first line is a bold rule, and flags an edit to an existing
entry. Replaces:
`CHANGELOG.md`, an entry under a `## YYYY-MM-DD` heading at its top. USER, live on 2026-11-30:
*"let's make the changelog a folder with date-prefixed filenames so the conflicts don't happen
again"*. Ruling: #251.
