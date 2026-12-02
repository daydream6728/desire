**Memory is reserved for cross-workstream changes** ([#39](https://github.com/toumix/desire/pull/39))
— a turn that stays within one workstream writes nothing to MEMORY_REPO, its work PR is its
record; only changes affecting other PRs land in memory, whose review remains the feedback
channel. The board is rewritten by the turns that do land there. Replaces the unconditional
stacked-PR rule, and supersedes the stacking half of
[#30](https://github.com/toumix/desire/issues/30).
