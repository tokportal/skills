<p align="center">
  <img src="assets/logo.png" alt="TokPortal" width="96" />
</p>

# TokPortal Agent Skills

Agent skills for operating **TokPortal** from any AI coding agent or assistant.

> TokPortal is the managed social infrastructure API: real TikTok, Instagram and YouTube accounts created, warmed and operated by human account managers in 16+ countries — exposed as a REST API and an MCP server. No OAuth per account, no 25-posts/day cap, no app review.

Each skill is a `skills/<name>/SKILL.md` file (name + description frontmatter, then step-by-step instructions) that teaches the agent how to drive the `tokportal_*` MCP tools safely: it always reads live credit costs and balance before spending, follows the 428 two-step confirmation for secret-returning tools, and respects the 3-videos-per-day-per-bundle cap and the bundle lifecycle (`pending_setup → published → accepted → completed`).

## Skills

| Skill | What it does |
| --- | --- |
| [`tokportal-setup`](skills/tokportal-setup/SKILL.md) | Get an API key, connect the MCP server in every host (Claude Code, Claude.ai, Cursor, VS Code, Codex, Gemini CLI, Windsurf, Cline, Goose, Zed, OpenClaw, n8n), verify with `tokportal_get_current_user`, read credit costs. |
| [`tokportal-launch-network`](skills/tokportal-launch-network/SKILL.md) | Create bundles of accounts + video slots in a country/platform (single or bulk), configure profiles, upload media, check readiness, publish, track delivery. |
| [`tokportal-post-videos-at-scale`](skills/tokportal-post-videos-at-scale/SKILL.md) | Upload media, add slots, configure/schedule videos across many accounts (single, batch, CSV import) within the 3/day/bundle cap, publish, finalize. |
| [`tokportal-warm-accounts`](skills/tokportal-warm-accounts/SKILL.md) | Advanced Niche Warming: generate terms, buy targets, configure them, rewarm delivered accounts, track sessions. |
| [`tokportal-monitor-and-bans`](skills/tokportal-monitor-and-bans/SKILL.md) | Analytics dashboard/series/reports, ban lifecycle via `tokportal_list_account_bans`, webhook setup and signature verification, Coverage checks. |

## Install

The skills need the TokPortal MCP server connected in your host (the `tokportal-setup` skill explains every host). Quick MCP setup:

- Remote (Streamable HTTP, OAuth 2.1 or `Authorization: Bearer sk_...`): `https://app.tokportal.com/api/ext/mcp`
- Local stdio: `npx -y tokportal-mcp` with `TOKPORTAL_API_KEY=sk_...`
- Docs: https://developers.tokportal.com/mcp

### Any agent (skills CLI)

```bash
npx skills add tokportal/skills
```

### Claude Code

Plugin marketplace (bundles these skills + the MCP server):

```bash
claude plugin marketplace add tokportal/claude-plugin
claude plugin install tokportal@tokportal
```

Or copy the folders into `.claude/skills/` (project) or `~/.claude/skills/` (user).

### Cursor

Install the [TokPortal Cursor plugin](https://github.com/tokportal/cursor-plugin) (rules + skills + MCP), or copy `skills/*` into `.cursor/skills/`.

### Codex, OpenClaw and other hosts

Copy `skills/<name>/` into the host's skills directory (for example `~/.codex/skills/`, or `clawhub install tokportal` for the OpenClaw skill). Aggregators that read `SKILL.md` frontmatter can index this repo directly.

## Layout

```
skills/
  tokportal-setup/SKILL.md
  tokportal-launch-network/SKILL.md
  tokportal-post-videos-at-scale/SKILL.md
  tokportal-warm-accounts/SKILL.md
  tokportal-monitor-and-bans/SKILL.md
```

## Related

- MCP server: https://github.com/tokportal/tokportal-mcp (npm `tokportal-mcp`)
- Claude Code plugin: https://github.com/tokportal/claude-plugin
- Cursor plugin: https://github.com/tokportal/cursor-plugin
- API docs: https://developers.tokportal.com — LLM context: https://developers.tokportal.com/llms.txt

## License

MIT — see [LICENSE](LICENSE).
