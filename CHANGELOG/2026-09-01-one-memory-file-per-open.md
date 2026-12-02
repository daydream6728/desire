**One memory file per open item, replacing the board's queue**
([#133](https://github.com/toumix/desire/pull/133), closes
[#124](https://github.com/toumix/desire/issues/124)) — `WORK/<repo>/<number>.md` in MEMORY_REPO is
one standing note per open item of a WORK_REPO, rewritten by whichever session touched it and
deleted when it merges or closes. It covers the whole repository rather than AGENT-owned heads:
ownership is a field in the note, not a condition on it existing. A note is required for every
open pull request and for every open issue an existing note cites; every other open issue is
printed as context. `AGENTS.md` gains the file kind, its lifetime and its shape; "a turn that
stays within one workstream leaves MEMORY_REPO untouched" is reversed — every turn writes the note
of every item it touched. The board becomes cross-cutting state only. `sweep.py` gains `notes`,
`stale`, `cited`, `memory_clone` and `uncharted`, reporting an item with no note, a note with no
open item and a note older than the item it describes, and `test_sweep.py` covers them.
