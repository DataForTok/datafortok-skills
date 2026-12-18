# DataForTok skills: TikTok research skills for AI agents

Twelve open-source Agent Skills that turn public TikTok data from [DataForTok](https://datafortok.com) into research: break down why a video went viral, find the outlier videos in a list, analyze hooks and captions, benchmark engagement, vet a creator before a deal, research competitors, generate content ideas from real numbers, and more. They run in Claude Code, Grok Build (formerly Cursor), OpenAI Codex, GitHub Copilot, Gemini CLI and any agent that supports the [Agent Skills](https://agentskills.io) format.

The skills are free (MIT). The data comes from **DataForTok, the TikTok data API built for AI agents: public data only, no TikTok login, pay per result.** New accounts get **100 free lookups (400 credits), no card**: sign up at [datafortok.com](https://datafortok.com).

```bash
npx skills add DataForTok/datafortok-skills
```

## Install

All skills:

```bash
npx skills add DataForTok/datafortok-skills
```

One skill: `npx skills add DataForTok/datafortok-skills --skill tiktok-outlier-finder`

**Claude Code plugin** (skills plus the DataForTok MCP server; asks for your API key once and stores it in Claude Code's credential store):

```
/plugin marketplace add DataForTok/datafortok-skills
/plugin install datafortok@datafortok
```

**OpenAI Codex plugin** (skills plus the MCP server; Codex signs in with OAuth on first use):

```bash
codex plugin marketplace add DataForTok/datafortok-skills
codex plugin add datafortok@datafortok
```

**Gemini CLI extension** (skills, `GEMINI.md` context and the MCP server):

```bash
gemini extensions install https://github.com/DataForTok/datafortok-skills
```

Then run `/mcp auth datafortok` in Gemini CLI to sign in.

**Grok Build (formerly Cursor) and Kiro**: add this repository as a plugin or power from its GitHub URL, `https://github.com/DataForTok/datafortok-skills` (Kiro: Powers > Add Custom Power > Import power from GitHub). Both read `skills/` and connect the MCP server with an OAuth sign-in.

Manual: copy any folder under `skills/` into your agent's skills directory (for Claude Code, `~/.claude/skills/` or `.claude/skills/` in a project).

### What runs and where data goes

The skills are Markdown plus `scripts/dft.py` (Python standard library), which reads `DATAFORTOK_API_KEY` and calls only `https://api.datafortok.com`, and `scripts/metrics.py`, which does the math on the fetched results locally (no network, no key). The plugin manifests connect the hosted MCP server at `https://api.datafortok.com/mcp`; nothing is installed or run locally besides the skill scripts. The Claude Code plugin stores your API key in Claude Code's credential store; the Codex, Gemini CLI, Grok Build and Kiro manifests hold no key and sign in with OAuth. Details in [SECURITY.md](SECURITY.md).

## Setup

You need a DataForTok API key: sign up at https://datafortok.com/signup (100 free lookups (400 credits) once your email is confirmed, no card) and create a key at https://datafortok.com/dashboard/keys. A free `sk_test_` key returns sample data, for trying the skills without spending credits.

Then either:

- set the key for the scripts: `export DATAFORTOK_API_KEY=sk_live_...`, or
- connect the MCP server (the Claude Code plugin does this for you; for other agents see [MCP setup](https://github.com/DataForTok/datafortok-examples/tree/main/mcp)).

The skills use the MCP tools when they are connected, and the bundled `scripts/dft.py` (Python 3.9+, standard library only) otherwise. The research skills compute every rate, median and baseline with `scripts/metrics.py`, so no number in a report is worked out by hand.

## Skills

Every skill states its cost before it fetches anything: **4 credits per result**, where one profile or one video is one result. That is $1.20-2.00 per 1,000 results depending on the credit pack ([prices](https://datafortok.com/pricing)); failed jobs are free.

| Skill | Use it when | You get | Credits per run |
|---|---|---|---|
| [`tiktok-viral-video-breakdown`](skills/tiktok-viral-video-breakdown) | "Why did this video go viral?" | Saves vs likes, shares and comments per 1,000 plays, plays vs followers and vs the creator's baseline, the caption hook, what to copy | (2 + baseline videos) x 4 |
| [`tiktok-outlier-finder`](skills/tiktok-outlier-finder) | "Which of these videos beat the creator's usual numbers?" | Each video vs its creator's own median, breakout videos (3x+) and flops, age-checked | (videos + creators) x 4 |
| [`tiktok-caption-hook-analyzer`](skills/tiktok-caption-hook-analyzer) | "What hooks and captions work in my niche?" | Top third vs bottom third by caption feature, best hooks quoted, hook templates with sources | videos x 4 (+ creators x 4) |
| [`tiktok-engagement-benchmark`](skills/tiktok-engagement-benchmark) | "Is this engagement rate good for their size?" | Percentile ranks vs a same-band peer set measured the same way, formula stated | (accounts + videos) x 4 |
| [`tiktok-creator-vetting`](skills/tiktok-creator-vetting) | "Should we pay this creator?" | 10 checks (reach vs followers, consistency, one-hit dependence, brand posts...), clear / check further / concern, cost per 1,000 plays | (1 + videos) x 4 |
| [`tiktok-competitor-research`](skills/tiktok-competitor-research) | "What do our competitors post, and what works for them?" | Content mix, cadence, each competitor's best videos vs their baseline, openings for you | (accounts + videos) x 4 |
| [`tiktok-content-ideas`](skills/tiktok-content-ideas) | "What should I post next?" | Video ideas built from the niche's proven videos, each citing its sources and numbers, optional two-week plan | (videos + creators) x 4 |
| [`tiktok-creator-analysis`](skills/tiktok-creator-analysis) | "Research this creator" | A brief: audience, likes per video, engagement per video, what their best posts share, flags | (1 + videos) x 4 |
| [`tiktok-creator-comparison`](skills/tiktok-creator-comparison) | "Which of these creators is the best fit?" | A ranked table for your goal, by size band, with the method stated | (creators + videos) x 4 |
| [`tiktok-campaign-report`](skills/tiktok-campaign-report) | "How did these campaign posts do?" | Totals, per-post table, cost per 1,000 plays, gone/private posts, missing tags | posts x 4 |
| [`tiktok-video-stats-tracker`](skills/tiktok-video-stats-tracker) | "Track this video for a week" | Scheduled snapshots in a CSV, growth and growth-per-hour report | videos x snapshots x 4 |
| [`datafortok-api`](skills/datafortok-api) | You need TikTok profile or video numbers, or code that fetches them | The right call, cost check, error handling, field reference | 4 per lookup |

Where a skill needs several videos, you give it the video URLs (copy them from the profile grid, a spreadsheet or a campaign brief). `scripts/dft.py` and `scripts/metrics.py` are the same files in every skill that ships them, so each skill works when installed on its own.

## Example prompts

- "Why did this video blow up? <url>. Here are 6 of the creator's other recent videos: <urls>."
- "Here are the latest 15 videos from @brand_a and @brand_b. Which ones broke out, and what do they have in common?"
- "Analyze the hooks in these 40 skincare videos and give me 5 hook templates."
- "Is a 6% engagement rate good for @creator? Benchmark them against these 8 creators their size: <handles and urls>."
- "We're about to pay @creator $2,000. Vet them from their last 10 videos: <urls>."
- "Here are our 3 competitors and their last 10 videos each. What do they post and where's the gap?"
- "Give me 10 video ideas for a budget running app from these videos: <urls>."
- "Analyze @tiktok as a creator. Here are 5 of its videos: <urls>."
- "Track these three videos every 6 hours for 3 days and tell me which one took off first."
- "Compare these 8 creators for a sponsorship of a budget running app and give me a top 3."
- "Here are the 24 posts from our November campaign and the $6,000 budget. Build the client report."

## Design principles

1. **Every number is fetched, never estimated.** Skills cite the fetch time, say when counts are rounded by TikTok, and say so when data is missing. Benchmarks come from peers measured in the same run, never from outside "industry averages".
2. **Cost before action.** Skills state the credits a run will use (4 per result) and ask before large or scheduled runs.
3. **Honest about the sample.** User-picked videos are not a random sample; the reports say so.
4. **Sample data is never reported as real.** Results from `sk_test_` keys are labelled.
5. **Profiles and videos.** Every skill works from the profile and video endpoints; where a list of videos is needed, you pass the URLs.
6. **Methods are stated.** Formulas, baselines, thresholds and sample size appear in every report, and default rules are labelled as defaults.

## What DataForTok returns

- **Profile** (`POST /v1/tiktok/profile`): followers, following, total likes, video count, verified, private, bio, avatar, user id. Counts are exact.
- **Video** (`POST /v1/tiktok/video`): plays, likes, comments, shares, saves (rounded by TikTok when large), caption, author, posted time, duration, sound, hashtags, mentions, tagged location, media URLs (expire after about 48 hours).
- **Price:** 4 credits per result; packs from $10 for 20,000 credits ($2.00 per 1,000 results) to $600 for 2,000,000 ($1.20 per 1,000). Failed jobs are free. Prices checked 2026-12-15; current prices at https://datafortok.com/pricing.

Docs: https://datafortok.com/docs · llms.txt: https://datafortok.com/llms.txt · Privacy: https://datafortok.com/legal/privacy

DataForTok is independent: not affiliated with TikTok, ByteDance or DataForSEO.

## License

MIT
