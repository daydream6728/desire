**Memory PRs open ready for review, not draft** — memory PRs only, not work PRs, where a draft is
what says a `TODO.md` is still open.

Same PR fixes `check-approval.sh`, which only ever queried `pulls/comments`: a 🚀 on a plain PR
comment lives under `issues/comments` and was reported as *not approved*. It now queries both.
