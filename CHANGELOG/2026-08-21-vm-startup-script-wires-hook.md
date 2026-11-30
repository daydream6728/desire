**The VM startup script wires the hook for multi-repo sessions**
([#104](https://github.com/toumix/desire/pull/104), closes
[#103](https://github.com/toumix/desire/issues/103)) — the environment's startup script writes
`/home/user/.claude/settings.json` pointing `SessionStart` at the hook by absolute path. The
snippet lands in the README's new Verified commits section, with the key setup — generate,
register as a signing key, paste into `AGENTS_SIGNING_KEY`. Extends the two hook entries below,
same day.
