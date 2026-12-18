---
name: tiktok-viral-video-breakdown
description: TikTok viral video breakdown - why a TikTok video worked, from its public numbers. Fetches the video and its creator's profile, then reads saves vs likes, shares and comments per 1,000 plays, plays vs followers, plays per day, the caption hook, length, format and sound, and compares the video with the creator's own other videos. Use when the user shares a TikTok video and asks why it went viral, what made it work, or what to copy from it. Data comes from the DataForTok TikTok API (datafortok.com), no TikTok login needed.
license: MIT
compatibility: Needs the DataForTok MCP server connected (bundled with this plugin; sign in with a DataForTok account).
metadata:
  author: DataForTok
  version: "1.0"
  homepage: https://datafortok.com
---

# TikTok viral video breakdown

Explain why one video worked, using only numbers fetched in this session. Every claim in the breakdown points to a number; never estimate a number you did not fetch, and never quote an outside "average engagement rate".

## Data and cost

- **Data:** the [DataForTok](https://datafortok.com) TikTok API through this plugin's MCP server: tools `tiktok_profile` and `tiktok_video`. New accounts get 100 free lookups (400 credits), no card. Tools missing or asking to sign in? Tell the user to connect the DataForTok server in their plugin or connector settings and sign in (https://datafortok.com/signup). If a tool answers `status: running`, call `get_job` with its id later; never call the scraper again for the same input, that is a second charge.
- **Math:** compute with the formulas in this skill, and show the inputs next to each derived number ("4.2% = 21,000 plays / 500,000 followers") so the reader can check it.
- **Cost:** 4 credits per result. This skill: 1 video + 1 profile + N baseline videos = (2 + N) x 4 credits (no baseline: 8 credits; 8 baseline videos: 40 credits). Say the total before fetching.

## Inputs

1. The video URL (browser link, short link or id). Up to 3 videos; break each down separately.
2. **Recommended: 3-10 other recent videos by the same creator** as the baseline. Without them, "viral" can only be judged against the follower count. Ask once; if the user has none, go on and say what the baseline would add.
3. Optional: why they ask (copy the format for a brand, explain a client's hit, learn for their own account).

## Workflow

1. **Fetch the video.** `unavailable` -> stop: `not_found` means deleted, hidden or never existed; `private` means a private account.
2. **Fetch the creator's profile** (`author.username`). A private profile still returns its card.
3. **Fetch the baseline videos.** Drop and list any whose `author.username` is not the same creator.
4. **Compute** (all from `stats`, rates per play):
   - per 1,000 plays: likes, comments, shares, saves (= rate x 10);
   - engagement rate = (likes + comments + shares + saves) / plays;
   - saves per like, shares per like, comments per like;
   - plays as % of followers; age in days; plays per day = plays / age;
   - with a baseline: plays vs the creator's median plays (`playsVsBaseline`), and each rate vs the creator's median rate.
5. **Read the signals.** State each as "number, then what it suggests", and only against the creator's own baseline or the other videos the user gave:
   - **Reach beyond followers:** plays well above the follower count mean the video was shown far past the creator's audience (plays count views, not unique people).
   - **Saves high vs likes:** people kept it to come back to: a tutorial, list, recipe or reference.
   - **Shares high vs likes:** people sent it to someone: relatable, funny, or useful to a friend.
   - **Comments high vs likes:** it started a conversation: a question, a take, a debate. Check whether the caption asks something.
   - **Likes high, saves and shares low:** liked in the moment, little reason to keep or send.
   - **Plays far above baseline, rates at or below baseline:** the reach came from distribution (sound, timing, a trend), not from unusually strong reactions.
   Without a baseline, report the ratios and say they are not compared against anything.
6. **Caption and format** (from the result): the hook (first line of the caption, without hashtags), whether it is a question, uses a number, "POV", "how to", or "you"; calls to action (follow, save, comment, share, link in bio, part N); caption length; hashtags; `type` (video or photo slideshow); `durationSeconds`; original sound or library track (`music.original`, `music.title`); posted weekday and hour (UTC). Compare each with the baseline videos when you have them.
7. **What to copy:** 3-5 bullets, each tied to a signal above ("Saves per like 0.21 vs the creator's 0.06: make it a save-worthy checklist").

## Output format

```markdown
# Why this video worked: @<creator>, <posted date> (<fetched at, UTC>, DataForTok data)

**In one line:** <the main reason, tied to the strongest number>

| Metric | This video | Creator baseline (median of N) |
|---|---|---|
| Plays | ... | ... |
| Plays vs baseline | ...x | 1.0x |
| Plays as % of followers | ...% | ...% |
| Plays per day | ... | ... |
| Engagement rate | ...% | ...% |
| Likes / comments / shares / saves per 1,000 plays | ... | ... |
| Saves per like / shares per like | ... | ... |

## Signals
- <signal>: <number> -> <what it suggests>

## Hook and format
- Hook: "<first line>" (<question / number / POV / ...>)
- <length, type, sound, hashtags, posting time, calls to action>

## What to copy
1. ...

## Limits
One video, fetched at <time>. TikTok rounds large counts. DataForTok returns the numbers and the caption, not the footage: watch the first 3 seconds yourself for the visual or spoken hook. Cost: <credits> credits.
```

## Pitfalls

- A video younger than 2 days is still moving: say its numbers are early and offer to re-check later (the tiktok-video-stats-tracker skill does this on a schedule).
- Old videos collect plays for longer: compare plays per day, not only plays, when the baseline videos differ in age.
- A baseline of 3 videos is thin; say how many it has.
- Don't say why a video "went viral" as fact: the numbers show what happened, the reasons are inferences. Word them as such.
- `mode: "test"` results are made-up sample data: label the breakdown "SAMPLE DATA" and draw no conclusions.
