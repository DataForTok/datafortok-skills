# DataForTok plugin for Claude

Public TikTok profile and video data in Claude: the [DataForTok](https://datafortok.com) remote MCP server (`https://api.datafortok.com/mcp`) plus twelve TikTok research skills. The skills are free (MIT); the data comes from your DataForTok account: 100 free lookups (400 credits), no card.

| Skill | What it does |
|---|---|
| `tiktok-viral-video-breakdown` | Why one video worked: saves vs likes, shares, plays vs followers and vs the creator's baseline, the caption hook |
| `tiktok-outlier-finder` | Which videos in a list beat (or missed) their creator's own baseline |
| `tiktok-caption-hook-analyzer` | Caption and hook patterns of the top third vs the bottom third, with hook templates |
| `tiktok-engagement-benchmark` | One account's engagement ranked against a same-size peer set, formula stated |
| `tiktok-creator-vetting` | Pre-deal checks: reach vs followers, consistency, one-hit dependence, brand posts, cost per 1,000 plays |
| `tiktok-competitor-research` | What competitors post, what works for each, and the openings |
| `tiktok-content-ideas` | Video ideas built from the niche's proven videos, each citing its sources |
| `datafortok-api` | Fetch a profile's follower, like and video counts, or a video's plays, likes, comments, shares and saves |
| `tiktok-creator-analysis` | A short, sourced brief on one creator from their profile and a sample of videos |
| `tiktok-creator-comparison` | Several creators side by side, ranked for a stated goal |
| `tiktok-campaign-report` | Totals, engagement and cost per view for a list of campaign posts |
| `tiktok-video-stats-tracker` | Snapshots of videos over time in a CSV, with growth per hour |

Where a skill needs several videos, give it the video URLs. Every skill states its cost before fetching: 4 credits per result (one profile or one video).

## Sign in

The server uses OAuth: when Claude first calls a DataForTok tool, sign in with your DataForTok account. New accounts get 100 free lookups (400 credits) after confirming the email, no card. A result costs 4 credits; a failed job costs nothing.

## Data

The plugin stores nothing itself. It sends TikTok usernames and video URLs to `api.datafortok.com` only, and returns public data. The tracker skill writes a CSV in your working folder when you ask it to. Privacy policy: https://datafortok.com/legal/privacy. Terms: https://datafortok.com/legal/terms.

Docs: https://datafortok.com/docs · Contact: info@datafortok.com · License: MIT
