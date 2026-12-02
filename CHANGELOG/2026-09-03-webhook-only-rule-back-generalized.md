**The webhook-only rule is back, generalized rather than restored verbatim**
(`AGENTS.md`) — a runtime that can wake on GitHub events watches a PR by webhook and never
schedules a timed self check-in; #136 dropped this sentence when it added the Codex heartbeat,
which is now scoped explicitly to runtimes that cannot wake on a webhook, Codex being the
standing case. Corrects the entry below, from earlier the same day, which wrongly said the old
rule "never changed."
