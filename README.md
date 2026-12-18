# DataForTok skills: TikTok research workflows for AI agents

Agent Skills that turn public TikTok data from [DataForTok](https://datafortok.com) into research: analyze a creator, track a video's stats over time, compare creators, report on a campaign. They run in Claude Code, Grok Build (formerly Cursor), OpenAI Codex, GitHub Copilot, Gemini CLI and any agent that supports the [Agent Skills](https://agentskills.io) format.

The data comes from **DataForTok, the TikTok data API built for AI agents: public data only, no TikTok login, pay per result.**

## Install

```bash
npx skills add DataForTok/datafortok-skills
```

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

The skills are Markdown plus `scripts/dft.py` (Python standard library), which reads `DATAFORTOK_API_KEY` and calls only `https://api.datafortok.com`. The plugin manifests connect the hosted MCP server at `https://api.datafortok.com/mcp`; nothing is installed or run locally besides the skill scripts. The Claude Code plugin stores your API key in Claude Code's credential store; the Codex, Gemini CLI, Grok Build and Kiro manifests hold no key and sign in with OAuth. Details in [SECURITY.md](SECURITY.md).

## Setup

You need a DataForTok API key: sign up at https://datafortok.com/signup (400 free credits = 100 results once your email is confirmed, no card) and create a key at https://datafortok.com/dashboard/keys. A free `sk_test_` key returns sample data, for trying the skills without spending credits.

Then either:

- set the key for the scripts: `export DATAFORTOK_API_KEY=sk_live_...`, or
- connect the MCP server (the Claude Code plugin does this for you; for other agents see [MCP setup](https://github.com/DataForTok/datafortok-examples/tree/main/mcp)).

The skills use the MCP tools when they are connected, and the bundled `scripts/dft.py` (Python 3.9+, standard library only) otherwise.

## Skills

| Skill | Use it when | You get |
|---|---|---|
| [`datafortok-api`](skills/datafortok-api) | You need TikTok profile or video numbers, or code that fetches them | The right call, cost check, error handling, field reference |
| [`tiktok-creator-analysis`](skills/tiktok-creator-analysis) | "Research / vet this creator" | A brief: audience, likes per video, engagement per video, what their best posts share, flags |
| [`tiktok-video-stats-tracker`](skills/tiktok-video-stats-tracker) | "Track this video for a week" | Scheduled snapshots in a CSV, growth and growth-per-hour report |
| [`tiktok-creator-comparison`](skills/tiktok-creator-comparison) | "Which of these creators is the best fit?" | A ranked table for your goal, by size band, with the method stated |
| [`tiktok-campaign-report`](skills/tiktok-campaign-report) | "How did these campaign posts do?" | Totals, per-post table, cost per 1,000 plays, gone/private posts, missing tags |

`scripts/dft.py` is the same file in every skill, so each skill works when installed on its own.

## Example prompts

- "Analyze @tiktok as a creator. Here are 5 of its videos: <urls>."
- "Track these three videos every 6 hours for 3 days and tell me which one took off first."
- "Compare these 8 creators for a sponsorship of a budget running app and give me a top 3."
- "Here are the 24 posts from our November campaign and the $6,000 budget. Build the client report."

## Design principles

1. **Every number is fetched, never estimated.** Skills cite the fetch time and say when counts are rounded by TikTok.
2. **Cost before action.** Skills state the credits a run will use (4 per result) and ask before large or scheduled runs.
3. **Honest about the sample.** User-picked videos are not a random sample; the reports say so.
4. **Sample data is never reported as real.** Results from `sk_test_` keys are labelled.
5. **Profile and video only.** DataForTok also has comments, search and profile-videos endpoints; these skills use profile and video.

## What DataForTok returns

- **Profile** (`POST /v1/tiktok/profile`): followers, following, total likes, video count, verified, private, bio, avatar, user id. Counts are exact.
- **Video** (`POST /v1/tiktok/video`): plays, likes, comments, shares, saves (rounded by TikTok when large), caption, author, posted time, duration, sound, hashtags, mentions, tagged location, media URLs (expire after about 48 hours).
- **Price:** 4 credits per result; packs from $10 for 20,000 credits ($2.00 per 1,000 results) to $600 for 2,000,000 ($1.20 per 1,000). Failed jobs are free. Prices checked 2026-12-15; current prices at https://datafortok.com/pricing.

Docs: https://datafortok.com/docs · llms.txt: https://datafortok.com/llms.txt · Privacy: https://datafortok.com/legal/privacy

DataForTok is independent: not affiliated with TikTok, ByteDance or DataForSEO.

## License

MIT
