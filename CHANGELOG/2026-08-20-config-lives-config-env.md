**The config lives in `config.env`** ([#94](https://github.com/toumix/desire/pull/94)) — `USER`,
`AGENT`, `AGENT_EMAIL`, `WORK_REPOS`, `MEMORY_REPO`, `DESIRE_REPO`, `APPROVE_EMOJI`, `REVIEWER`,
`AGENT_FOOTER` and `ADOPTED_PRS` are set there, one `KEY=value` per line, `CLAUDE.md` imports it
into every session, and `AGENTS.md`'s Config section points at it rather than naming them.
`session-start.sh` reads it to set `user.name` and `user.email` globally on every remote session,
before the first commit of a turn; `sweep.py`'s `config()` parses it. Replaces the Config block
of `AGENTS.md`.
