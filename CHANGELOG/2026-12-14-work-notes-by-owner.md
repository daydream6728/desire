**A `WORK/` note's path names its repository's owner as well as its name:
`WORK/<owner>/<repo>/<number>.md`** (`AGENTS.md`, `EVENING.md`, `OPERATIONS.md`,
`template/memory/`, `.agents/skills/work-notes/`) — the note of `octo/lib#489` moves from
`WORK/lib/489.md` to `WORK/octo/lib/489.md`. The sweep, the memory lint and the
work-notes check read that path, so one number in two repositories that share a name is
two notes. A title names the item `<repo>#<number>` or `<owner>/<repo>#<number>`. The memory lint
no longer refuses two WORK_REPOS that share a name, and counts a bare `<repo>#<number>` citation
only for a name no other WORK_REPO has, and reads each WORK_REPO once. USER, live on 2026-12-14: *"just add one more level to the
folder structure"*. Ruling: #273.
