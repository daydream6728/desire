**Birdsong keeps a fork's `main` rebased onto upstream** (`AGENTS.md`, `BIRDSONG.md`) — at the
start of every run it fetches both `main` branches, rebases the fork-only commits onto upstream,
updates the fork with `--force-with-lease`, and verifies that upstream is a strict prefix of the
fork. Replaces the upstream pull-request-and-merge rule of 2026-08-12.
