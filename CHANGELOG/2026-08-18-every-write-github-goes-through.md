**Every write to GitHub goes through the MCP tools** (same PR, closes
[#83](https://github.com/toumix/desire/issues/83)) — `GITHUB_TOKEN` is for reads only, and a turn
asserts `mcp__github__get_me` is AGENT before its first write. `add_reply_to_pull_request_comment`
takes the 👀 on a review comment, replacing the raw POST of 2026-08-16 below. #83's third
proposal, naming the other identity in the Config, is declined.
