---
name: tiktok-outlier-finder
description: TikTok outlier finder - which videos beat their creator's own baseline. Takes a list of TikTok video URLs from one or several creators, fetches each video's plays and engagement, measures every video against the median of the same creator's other videos, and flags breakout videos (3x the baseline or more, adjustable) and flops, with plays per day and plays vs followers. Use when the user asks which TikTok videos overperformed, what a creator's or competitor's breakout posts are, or which videos are worth studying. Data comes from the DataForTok TikTok API (datafortok.com), no TikTok login needed.
license: MIT
compatibility: Needs the DataForTok MCP server connected (bundled with this plugin; sign in with a DataForTok account).
metadata:
  author: DataForTok
  version: "1.0"
  homepage: https://datafortok.com
---

# TikTok outlier finder

A video with 200,000 plays is a flop for a creator who usually gets 2 million and a breakout for one who usually gets 20,000. This skill measures each video against its own creator's baseline, from numbers fetched in this session. Never estimate a number you did not fetch.

## Data and cost

- **Data:** the [DataForTok](https://datafortok.com) TikTok API through this plugin's MCP server: tools `tiktok_profile` and `tiktok_video`. New accounts get 100 free lookups (400 credits), no card. Tools missing or asking to sign in? Tell the user to connect the DataForTok server in their plugin or connector settings and sign in (https://datafortok.com/signup). If a tool answers `status: running`, call `get_job` with its id later; never call the scraper again for the same input, that is a second charge.
- **Math:** compute with the formulas in this skill, and show the inputs next to each derived number ("4.2% = 21,000 plays / 500,000 followers") so the reader can check it.
- **Cost:** 4 credits per result. This skill: videos + one profile per creator = (videos + creators) x 4 credits (2 creators with 15 videos each: 32 results = 128 credits). Say the total before fetching; ask first above 25 results.

## Inputs

1. **Video URLs: at least 4 per creator, ideally 10-30.** Each video is measured against the creator's other videos, so a creator needs 3 others for a baseline. The best sample is the creator's latest N videos in a row (copied from the profile grid, skipping pinned posts), not a hand-picked set of hits.
2. Optional: the threshold (default 3x the baseline; 2x for small samples of steady creators).
3. Optional: skip the profiles to save credits. Without them, plays as % of followers is not measured.

## Workflow

1. **Fetch every video.** List `unavailable` ones (`not_found`: deleted, hidden or never existed; `private`: private account) and drop them.
2. **Fetch one profile per creator** (`author.username` of the videos), unless the user said not to.
3. **Compute per video:**
   - baseline = median plays of the same creator's **other** videos in the list (leave-one-out, so a big hit does not raise its own bar);
   - plays vs baseline = plays / baseline; **outlier** at threshold or more, **flop** at 1/threshold or less;
   - engagement rate = (likes + comments + shares + saves) / plays, and engagement vs the creator's median of the other videos;
   - age in days, plays per day, plays as % of followers.
   Creators with fewer than 4 videos in the list get no baseline: list them as "not scored".
4. **Check age before calling an outlier.** Older videos had longer to collect plays. If an outlier is much older than the creator's other videos, compare plays per day too, and say when the age difference explains part of the gap.
5. **Rank** outliers by plays vs baseline, across creators (the ratio is size-neutral). Separately, name the top 3 videos by engagement vs baseline: strong reactions without the reach are worth a look too.
6. **What the outliers share** (only with 3+ outliers): format (`type`), length, original sound vs library track, hashtags, hook (first caption line), posting weekday and hour (UTC). Claim a pattern only when at least 3 outliers show it and the rest of the list mostly does not; otherwise write "no shared pattern in this list". For one video in depth, hand over to the tiktok-viral-video-breakdown skill; for caption patterns, the tiktok-caption-hook-analyzer skill.

## Output format

```markdown
# TikTok outliers: <who> (<fetched at, UTC>, DataForTok data)

**Summary:** <N> videos from <C> creators. <k> outliers (>= <threshold>x their creator's baseline), <f> flops (<= 1/<threshold>x). <not scored list, if any>.

## Outliers
| Rank | Creator | Video | Posted | Plays | Creator baseline | Plays vs baseline | Plays/day | Plays % of followers | Eng. rate (vs baseline) |
|---|---|---|---|---|---|---|---|---|---|

## Flops
| Creator | Video | Posted | Plays | Baseline | Plays vs baseline |
|---|---|---|---|---|---|

## Per creator
| Creator | Followers | Videos in list | Median plays | Median eng. rate | Outliers | Flops |
|---|---|---|---|---|---|---|

## What the outliers share
- ...

## Method
Baseline: median plays of the creator's other videos in this list (needs 3+). Outlier: >= <threshold>x; flop: <= 1/<threshold>x. Sample: <latest N / user-picked>. Counts as of the fetch, rounded by TikTok once large. Cost: <credits> credits.
```

Offer a CSV of every video when the list has more than 15 videos.

## Pitfalls

- A hand-picked list of hits has no real baseline: say so when the user picked the videos.
- Videos younger than 2 days are still climbing; mark them "early" rather than calling them flops.
- Pinned videos are often old hits: if the user copied the profile grid with pinned posts, they distort the baseline.
- Different creators' plays are not comparable; ratios to their own baseline are. Do not rank outliers by raw plays across creators.
- `mode: "test"` results are made-up sample data: label the report "SAMPLE DATA" and do not name outliers as findings.
