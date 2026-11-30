**A spawned child attaches repos where its environment says attaching is expected**
(`.claude/skills/spawn/`, `README.md`) — the environment's startup script writes
`autoMode.environment` to the user-level settings file, with one line that names no repo and no
owner, in the same file that wires the SessionStart hook; the `spawn` skill checks for it before
spawning. A `permissions.allow` rule in `.claude/settings.json` changed nothing, and USER deleted
the file. Replaces: "Pre-approve the attach and register tools for the child"; the startup script writing
`/home/user/.claude/settings.json`. USER: *"dammit i thought i solved that problem by adding settings in the desire repo, spawn a third session to help me fix
it for good"*, *"i don't want the desire readme to have my list of repos explicitly added"*,
*"attaching a repo could be allowed by default?"*, *"why do we need two scripts? merge them"*. Ruling: #216.
