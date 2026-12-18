---
name: tiktok-video-stats-tracker
description: TikTok video stats tracker. Snapshots public TikTok videos' plays, likes, comments, shares and saves on a schedule into a CSV, then reports growth, growth per hour, and when a video stalled or took off. Use when the user wants to monitor a video, measure a campaign or launch post over days, watch a video go viral, or build a TikTok stats time series. Data comes from the DataForTok TikTok API (datafortok.com), no TikTok login needed.
license: MIT
compatibility: Needs the DataForTok MCP server connected (bundled with this plugin; sign in with a DataForTok account).
metadata:
  author: DataForTok
  version: "1.0"
---

# TikTok video stats tracker

DataForTok returns a video's counts at the moment of the fetch. A time series is a set of fetches: this skill stores them in a CSV and reports the change.

## Setup

1. Get the video URLs from the user (browser URLs, short links or ids).
2. Agree the schedule and the cost: each snapshot of each video is one result (4 credits). Example: 5 videos x every 6 hours x 7 days = 140 results = 560 credits. Say the number before scheduling anything.
3. Pick the CSV path (default `tiktok_video_stats.csv` in the working directory).

## Take a snapshot

Call MCP `tiktok_video` once per URL. For each `ok` result, append one row to the CSV (create it with this header if it does not exist):

`fetched_at_utc,id,url,author,plays,likes,comments,shares,saves`

Use the result's `finishedAt` (or the current UTC time), `id`, the input URL, `author.username` and `stats.plays/likes/comments/shares/saves`. For `unavailable`, append the row with the status in place of the counts. A video that turns `not_found` later was deleted, hidden or taken down: report the time it disappeared.

## Repeat it (only with the user's go-ahead)

Take the next snapshot when the user asks, with a scheduled task in their Claude app, or in an n8n workflow (Schedule Trigger, then the DataForTok node's Video > Get, then a Google Sheets append). Do not repeat more often than hourly unless the user asks: TikTok rounds large counts, so frequent snapshots of big videos often show no change and still cost credits.

## Report

Read the CSV. Per video: first and latest snapshot, each stat's change, and change per hour. Then write:

```markdown
# TikTok video tracking report (<from> to <to>)

| Video | Snapshots | Plays now | Plays change | Plays/hour | Likes change | Comments change | Shares change | Saves change |
|---|---|---|---|---|---|---|---|---|

## What happened
- <video>: <grew fastest between X and Y / flattened after day N / disappeared at T>

## Notes
TikTok rounds large counts; changes under the rounding step do not show. Cost so far: <snapshots x 4> credits.
```

For "when did it take off", compare plays per hour between consecutive snapshots (read the CSV) and name the interval with the largest jump.

## Pitfalls

- Results with `mode: "test"` are sample data and do not change like real videos: never report them as growth.
- Snapshot times are fetch times (UTC), not TikTok's.
- Keep the CSV: results on DataForTok are kept 30 days, the CSV is your history.
