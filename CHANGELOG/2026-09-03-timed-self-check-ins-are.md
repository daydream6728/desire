**Timed self check-ins are denied in settings, not asked for in prose** (`template/memory/`) —
`.claude/settings.json` carries a `permissions.deny` on `send_later`, `create_trigger`,
`update_trigger`, `fire_trigger`, `ScheduleWakeup` and `CronCreate`, and `session-start.sh`
merges the same list into `~/.claude/settings.json` at every start, since the container is
fresh each time. The harness refuses the call before the model can make it.
