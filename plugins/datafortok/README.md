# DataForTok plugin for Claude

Public TikTok profile and video data in Claude: the DataForTok remote MCP server (`https://api.datafortok.com/mcp`) plus five research skills.

| Skill | What it does |
|---|---|
| `datafortok-api` | Fetch a profile's follower, like and video counts, or a video's plays, likes, comments, shares and saves |
| `tiktok-creator-analysis` | A short, sourced brief on one creator from their profile and a sample of videos |
| `tiktok-creator-comparison` | Several creators side by side, ranked for a stated goal |
| `tiktok-campaign-report` | Totals, engagement and cost per view for a list of campaign posts |
| `tiktok-video-stats-tracker` | Snapshots of videos over time in a CSV, with growth per hour |

## Sign in

The server uses OAuth: when Claude first calls a DataForTok tool, sign in with your DataForTok account. New accounts get 400 free credits (100 results) after confirming the email, no card. A result costs 4 credits; a failed job costs nothing.

## Data

The plugin stores nothing itself. It sends TikTok usernames and video URLs to `api.datafortok.com` only, and returns public data. The tracker skill writes a CSV in your working folder when you ask it to. Privacy policy: https://datafortok.com/legal/privacy. Terms: https://datafortok.com/legal/terms.

Docs: https://datafortok.com/docs · Contact: info@datafortok.com · License: MIT
