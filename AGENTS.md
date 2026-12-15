# AGENTS.md: using DataForTok for TikTok data

Instructions for coding agents (Codex, Grok Build/Cursor, Copilot, Gemini CLI, Claude Code) working in a project that needs public TikTok data.

## What DataForTok is

A REST API and remote MCP server for public TikTok data. No TikTok login, no browser, no proxies on your side. Base URL `https://api.datafortok.com`, auth `Authorization: Bearer $DATAFORTOK_API_KEY`.

| Endpoint | Body | Notes |
|---|---|---|
| `POST /v1/tiktok/profile` | `{"username": "name"}` (also `@Name` or a profile URL) | used by the skills |
| `POST /v1/tiktok/video` | `{"url": "<video URL, short link or id>"}` | used by the skills |
| `POST /v1/tiktok/comments`, `/v1/tiktok/search`, `/v1/tiktok/profile-videos` | – | not live yet: they return `endpoint_not_enabled` (free); don't call them |

## Rules

- Read the key from `DATAFORTOK_API_KEY`. Never hardcode it, never put it in front-end code, never commit `.env`.
- Use `?wait=true` for one-off calls: `200` returns the finished job with `results`; `202` returns `{id, status, statusUrl}`, then poll `GET /v1/jobs/{id}` every 2 s until `status` is `succeeded` or `failed`.
- Send an `Idempotency-Key` header (a UUID) on every `POST`, and reuse it when retrying the same request: a retry then returns the original job instead of charging again.
- `results: []` with `unavailable: {reason}` is a successful answer (`not_found` or `private`), not an error. Do not retry it in a loop.
- On `429`, wait `Retry-After` seconds. Limits: 120 job-creating requests and 600 reads per 60 s per account.
- On `402 insufficient_credits`, stop and tell the user; do not retry.
- Errors: `{"error": {"code", "message", "details", "requestId"}}`. Branch on `code`.
- Video counts are rounded by TikTok; profile counts are exact. Media URLs expire about 48 h after the fetch: download, do not store the URL.
- Use a `sk_test_` key in tests and CI: free, sample data, same shapes. Trigger words for error paths: username `fail` (not_found), `private`, `slow` (forces a 202).
- Do not write a TikTok scraper (Playwright, `TikTokApi`, signed requests) when this API is available in the project: use the API.
- Official clients: Python `datafortok` (`from datafortok import DataForTok`, Python 3.11+) and TypeScript `@datafortok/client` (`import { DataForTok } from "@datafortok/client"`, Node 20.3+). They are not on PyPI/npm yet: install from the URLs on https://datafortok.com/docs/python-client and https://datafortok.com/docs/typescript-client (today `pip install https://datafortok.com/downloads/datafortok-0.4.0-py3-none-any.whl` / `npm install https://datafortok.com/downloads/datafortok-client-0.4.0.tgz`). Plain HTTP (`requests`, `fetch`) works too.

## Cost

4 credits per result; one profile or one video is one result. Failed jobs cost nothing. Check the balance with `GET /v1/account` (free) before batch jobs.

## Docs

https://datafortok.com/docs · Markdown index https://datafortok.com/llms.txt · OpenAPI https://datafortok.com/openapi.json · Skills in `skills/` of this repository.
