# DataForTok in Gemini CLI

This extension connects the DataForTok remote MCP server (`https://api.datafortok.com/mcp`) and installs the DataForTok skills from `skills/`.

DataForTok is the TikTok data API built for AI agents: public data only, no TikTok login, pay per result.

## Connect

- The first time, run `/mcp auth datafortok` and sign in on datafortok.com. Pick **Test** mode for free sample data or **Live** mode for real data with a monthly credit cap.
- Without a sign-in the server answers `401 unauthenticated`: tell the user to run `/mcp auth datafortok`, or to add the server with an API key instead (`gemini mcp add --transport http --header "Authorization: Bearer <key>" datafortok https://api.datafortok.com/mcp`).

## Tools

- `tiktok_profile`, `tiktok_video`, `tiktok_comments`, `tiktok_search`, `tiktok_profile_videos`: each runs a job billed to the user's DataForTok account (4 credits per result, only when the job succeeds) and waits up to 50 seconds for it.
- `get_job`, `list_jobs`, `get_account`: free.

## Rules

- If a scraper tool answers with a job id and `status: running`, call `get_job` with that id a few seconds later. Never call the scraper tool again for the same input: that is a second charge.
- Before more than about 25 lookups, call `get_account`, tell the user the estimated credits (inputs x 4) and ask before going on.
- `results: []` with `unavailable` (`not_found` or `private`) is a finished answer, not an error. Do not retry it in a loop.
- Results with `mode: "test"` are sample data from a test sign-in or `sk_test_` key. Say so and never present those numbers as real.
- Video counts are rounded by TikTok once large; profile counts are exact. Media URLs expire about 48 hours after the fetch.

Docs: https://datafortok.com/docs/mcp-server · Markdown index: https://datafortok.com/llms.txt
