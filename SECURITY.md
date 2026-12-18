# Security

Report a vulnerability in these skills, the plugin manifests or the DataForTok service to info@datafortok.com with "Security" in the subject. Please do not open a public issue for it. We aim to reply within two working days.

## What this repository runs and sends

- **Skills** (`skills/*/SKILL.md`) are Markdown instructions. The bundled `scripts/dft.py` and `scripts/track_video.py` use the Python standard library only, read the API key from `DATAFORTOK_API_KEY`, and send requests only to `https://api.datafortok.com` (or `DATAFORTOK_BASE_URL` if you set it). They never print, log or store the key. `track_video.py` writes snapshots to a CSV file you name. `scripts/metrics.py` makes no network calls and reads no key: it computes rates and medians from result files you pass it and prints them (or writes a CSV you name).
- **MCP server**: every manifest (`.claude-plugin/plugin.json`, `.grok-plugin/mcp.json`, `mcp.json`, `gemini-extension.json`) points at the hosted server `https://api.datafortok.com/mcp`. No local server, package install, hook or post-install script runs.
- **Credentials**: the Claude Code plugin asks for your API key once and keeps it in Claude Code's credential store (`sensitive: true`). The other manifests carry no credential: the client signs in with OAuth on first use. API keys start with `sk_live_` (real data, credits) or `sk_test_` (free sample data).
- No telemetry. Nothing is sent anywhere except `api.datafortok.com`.
