**The prompts are slimmed: AGENTS.md keeps the rules, OPERATIONS.md holds the machinery**
(`AGENTS.md`, `OPERATIONS.md`, `README.md`) — historical justification that this changelog already
carries is cut from `AGENTS.md`, and the mechanism/recovery detail (config-reader paths, the
shallow-clone check, the sweep's `--since` semantics, footer matching, the signing-hook setup) moves
to a new `OPERATIONS.md` that `CLAUDE.md` does not import, so the every-session context is the rules
alone. No rule's meaning changes. `AGENTS.md` 276→195 lines. The README's "under a hundred lines"
claim is replaced with the rules-vs-machinery split.
