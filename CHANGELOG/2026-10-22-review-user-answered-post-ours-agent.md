**A review of USER's is answered by a post of ours, and an AGENT_FOOTER is ours only on USER's
handle** (`template/memory/.agents/skills/sweep/sweep.py`, `test_sweep.py`) — `ours(post, setup)`
is AGENT's own handle, or USER's handle carrying an AGENT_FOOTER, and `verdicts(...)` silences a
review on that instead of on `answered`, which is true of anybody but USER. The handle is read
before the footer: the marker means an agent wrote this, not *our* agent, and every other
prompter's agent runs the same runtimes. `authored(repo, number, body, setup)` is "this pull
request is ours" in any repo, and `owned` is that plus the WORK_REPOS clause, which binds only the
sign-off checks. An unanswered review on a head that is not ours is printed as context rather than
counted as a finding: `AGENTS.md` keeps the agents off somebody else's item and a review carries
no reactions endpoint, so no move of ours could clear one. The public copy is byte-identical to
MEMORY_REPO's live one.
