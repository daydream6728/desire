**The MEMORY_REPO day-PR-branch rule is standing permission, not a per-turn ask** (`AGENTS.md`) —
the branch clause is strengthened to say the day PR branch wins over whatever branch a session was
assigned *without asking USER each time*, and to name the case it kept snagging on: a harness or
task that pins the session to one branch and forbids pushing elsewhere without permission. USER's
standing grant is that authorization. Clarifies
[#45](https://github.com/toumix/desire/pull/45)'s "the open memory PR's branch wins over the
assigned one" rather than replacing it — it was being read as blocked by the per-session assignment.
