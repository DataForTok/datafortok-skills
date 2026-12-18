---
name: tiktok-caption-hook-analyzer
description: TikTok hook and caption analyzer - which caption patterns the best-performing videos in a list share. Fetches each video's caption and stats, pulls out the opening line (hook), questions, numbers, POV, how-to, you-language, calls to action, caption length, hashtag count and emoji, then compares the top third with the bottom third by a size-neutral performance measure and writes hook templates from the winners. Use when the user asks what hooks or captions work on TikTok in a niche, how to write TikTok captions, or wants caption patterns from their own or competitors' videos. Data comes from the DataForTok TikTok API (datafortok.com), no TikTok login needed.
license: MIT
compatibility: Needs the DataForTok MCP server connected (bundled with this plugin; sign in with a DataForTok account).
metadata:
  author: DataForTok
  version: "1.0"
  homepage: https://datafortok.com
---

# TikTok hook and caption analyzer

Find the caption patterns that separate the best videos in a list from the worst, using captions and numbers fetched in this session. Quote real captions; never invent a number, a caption or an example video.

## Data and cost

- **Data:** the [DataForTok](https://datafortok.com) TikTok API through this plugin's MCP server: tools `tiktok_profile` and `tiktok_video`. New accounts get 100 free lookups (400 credits), no card. Tools missing or asking to sign in? Tell the user to connect the DataForTok server in their plugin or connector settings and sign in (https://datafortok.com/signup). If a tool answers `status: running`, call `get_job` with its id later; never call the scraper again for the same input, that is a second charge.
- **Math:** compute with the formulas in this skill, and show the inputs next to each derived number ("4.2% = 21,000 plays / 500,000 followers") so the reader can check it.
- **Cost:** 4 credits per result. This skill: one result per video, plus one per creator if you use plays as % of followers (30 videos from 5 creators: 30-35 results = 120-140 credits). Say the total before fetching; ask first above 25 results.

## Inputs

1. **15-100 video URLs** from the same niche or account (fewer than 15 gives thirds of under 5 videos: say the result is indicative only).
2. Optional: the niche and the user's goal (more reach, more saves, more comments). The goal picks the measure in step 3.
3. The caption language. The feature rules below are written for English captions; for other languages, read the hooks yourself and say the automatic features were not used.

## Workflow

1. **Fetch every video.** Drop and list `unavailable` ones.
2. **Extract caption features per video** (from `description`, `hashtags`, `mentions`):
   - **hook** = first line of the caption with hashtags and mentions removed, cut at the first sentence end (max 150 characters);
   - hook features: `question` (has "?"), `number` (has a digit), `pov` (starts with "POV"), `howTo` ("how to / how I / how we / how you"), `secondPerson` ("you", "your"), `firstPerson` ("I", "my", "we"), `negative` ("stop", "don't", "never", "mistake", "wrong", "worst", "avoid", "nobody"), `curiosity` ("secret", "nobody tells", "wait for", "here's why", "the reason");
   - calls to action anywhere in the caption: `follow` ("follow for/me"), `save` ("save this / for later"), `comment` ("comment", "tell me", "let me know"), `share` ("share this", "send this", "tag a/someone"), `linkInBio`, `series` ("part 2", "pt 3");
   - caption characters and words, no caption text (hashtags only), hashtag count, mention count, emoji count.
3. **Pick one performance measure and state it** (first that applies):
   1. **plays vs the creator's own baseline** (median plays of their other videos in the list) when every creator has 4+ videos in the list; size-neutral;
   2. **plays as % of followers** (fetch one profile per creator) for lists of many creators with few videos each;
   3. **save rate** if the goal is saves, **comment rate** if the goal is comments, **engagement rate** = (likes + comments + shares + saves) / plays otherwise. Rates alone do not measure reach: say so.
   Never rank by raw plays across creators of different sizes.
4. **Split into thirds** by the measure. For each feature, count how many videos in the top third and in the bottom third have it. Report a feature as a pattern only when **at least 3 top-third videos have it and it is at least twice as common in the top third as in the bottom third** (or absent from the bottom third). Compare the medians of caption words, hashtag count and emoji count between the thirds the same way: report a difference, not a rule.
5. **Quote the hooks** of the top 5 and bottom 5 videos verbatim, with their measure.
6. **Write 5 hook templates** from the top-third hooks ("<number> <things> nobody tells you about <topic>"). Each template names the 1-3 videos it came from and their numbers. Do not promise results for a template.

## Output format

```markdown
# TikTok hooks and captions: <niche / accounts> (<fetched at, UTC>, DataForTok data)

**Measure:** <plays vs creator baseline / plays % of followers / save rate / engagement rate>, <N> videos, top and bottom third = <k> videos each.

## Patterns in the top third
| Feature | Top third | Bottom third | Pattern? |
|---|---|---|---|
| Question hook | 6 of 10 | 1 of 10 | yes |

## Best hooks (top 5)
1. "<hook>" - @creator, <measure value> (<link>)

## Weakest hooks (bottom 5)
1. ...

## Hook templates
1. `<template>` - from <video links>, <measure values>

## Limits
Captions only: the spoken or on-screen hook in the first seconds is not in the data. Correlation, not cause: topic and creator also differ between videos. <N> videos; English feature rules. Cost: <credits> credits.
```

## Pitfalls

- Hashtag-only captions have no hook text: count them as "no caption text", not as weak hooks.
- One creator with many videos can dominate a mixed list; say how many videos each creator has, and check a pattern is not one creator's habit.
- A caption feature that appears in 2 of 10 top videos is noise. Keep to the rule in step 4.
- `mode: "test"` results are made-up sample data and test captions: label the report "SAMPLE DATA" and present no patterns as findings.
