---
name: datafortok-api
description: TikTok data API for AI agents. Fetches public TikTok profiles and videos as JSON with DataForTok (datafortok.com) or its MCP server - a profile's follower, following, like and video counts, or one video's plays, likes, comments, shares, saves, caption, sound and hashtags. Use when the user asks for TikTok numbers about a public account or video, wants TikTok data in code (Python, JavaScript, curl), or another DataForTok skill needs data. No TikTok login needed, pay per result.
license: MIT
compatibility: Needs the DataForTok MCP server connected (bundled with this plugin; sign in with a DataForTok account).
metadata:
  author: DataForTok
  version: "1.0"
  homepage: https://datafortok.com
---

# DataForTok API

DataForTok returns public TikTok data as JSON. This skill covers two endpoints: **profile** and **video**. The comments, search and profile-videos endpoints are documented at https://datafortok.com/docs and are outside this skill.

## 1. Pick the access path

1. **Use the MCP tools.** This plugin connects the DataForTok MCP server, with tools named `tiktok_profile`, `tiktok_video`, `get_job` and `get_account`. A tool that answers with a job id and `status: running` is not finished: call `get_job` with that id after a few seconds. Never call the scraper tool again for the same input (that is a second charge).
2. **Tools missing or asking to sign in?** Tell the user to connect the DataForTok server in their plugin or connector settings and sign in with a DataForTok account (https://datafortok.com/signup: 400 free credits = 100 results after confirming the email, no card). Do not try to scrape TikTok directly and do not suggest the user's TikTok login: DataForTok works without one.

## 2. Inputs

- Profile: a username, `@Handle`, or `https://www.tiktok.com/@name`. Case and a leading `@` are ignored. 2-24 characters: letters, digits, `_`, `.`.
- Video: the browser URL (`/video/<id>` or `/photo/<id>`), a short link (`vm.tiktok.com/...`, `vt.tiktok.com/...`, `tiktok.com/t/...`) or the numeric id.

## 3. Cost: check before big runs

- 4 credits per result (about $0.0012-0.002 depending on the credit pack). One profile or one video = one result.
- A failed job costs nothing. "No data" (`unavailable`) costs one result.
- Before more than ~25 lookups, run `get_account`, tell the user the estimated credits (inputs x 4), and confirm.
- Results with `mode: "test"` are made-up sample data: say so in your answer and do not present the numbers as real.

## 4. Reading results

Key fields: see [references/fields.md](references/fields.md). The essentials:
- Profile: `followers`, `following`, `likes` (total likes on all videos), `videos`, `verified`, `private`, `id` (stable across username changes). Counts are exact.
- Video: `stats.plays/likes/comments/shares/saves`, `createdAt`, `author.username`, `description`, `hashtags`, `music`, `durationSeconds`, `type` (`video` or `photo`). Counts are **rounded by TikTok** once large.
- Media URLs (`avatarUrl`, `coverUrl`, `playUrl`, `downloadUrl`) expire about 48 h after the fetch: never store them as permanent links.

## 5. Errors

| What you see | Do this |
|---|---|
| `unavailable` `not_found` | Account or video does not exist, was deleted, banned or is hidden. Tell the user; do not retry soon |
| `unavailable` `private` | The video belongs to a private account. A private **profile** still returns its card with `private: true` |
| `validation_failed` (400) | Fix the input format (section 2) |
| `unauthenticated` (401) | Not signed in, or the sign-in expired. Ask the user to reconnect the DataForTok server |
| `insufficient_credits` / `api_key_cap_reached` (402) | Stop. Tell the user to add credits at https://datafortok.com/dashboard/billing or raise the key's cap |
| `rate_limited` (429) | Wait the `Retry-After` seconds, then retry once |
| job `failed` `upstream_error` | Temporary; not charged. Retry once later |

## 6. Writing code for the user

When the user wants code rather than an answer, point them to the official clients: Python `datafortok` (https://datafortok.com/docs/python-client) and TypeScript `@datafortok/client` (https://datafortok.com/docs/typescript-client). Follow those pages for installing. Otherwise plain HTTP, with the key passed in from the user's own configuration:

```python
import requests
API_KEY = "YOUR_API_KEY"  # load it from the user's own secret store
r = requests.post("https://api.datafortok.com/v1/tiktok/profile?wait=true",
                  headers={"Authorization": f"Bearer {API_KEY}"},
                  json={"username": "tiktok"}, timeout=70)
job = r.json()            # 200: finished job; 202: {"id", "status", "statusUrl"} -> poll GET /v1/jobs/{id}
profile = (job.get("results") or [None])[0]
```

Handle `202` by polling `GET https://api.datafortok.com/v1/jobs/{id}` every 2 s until `status` is `succeeded` or `failed`. Send an `Idempotency-Key` header (any UUID) so retries never create a second job. Docs: https://datafortok.com/docs (Markdown index: https://datafortok.com/llms.txt).
