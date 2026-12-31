# Focala customer MCP skills

Customer-facing skills for the hosted Focala MCP server (`https://app.focala.ai/api/mcp`, OAuth, Streamable HTTP). They teach an agent how to run marketer jobs with the Focala MCP tools ([65 tools](../README.md#tools-65) on the live server). Prefer `tools/list` on a live connection when the exact inventory matters.

Buyer insights (`get_buyer_insights`) cover themes and objections from buyer conversations. There is no pipeline or deal-attribution tool on this server.

Matching workflows are also registered as MCP prompts (`prompts/list` / `prompts/get`). Prompt args: `startDate` / `endDate` (YYYY-MM-DD, both or neither; no `period` enum), plus `focus`, and `competitor` where the skill supports it. When dates are omitted, range tools default to the last 30 complete UTC days; weekly pulse and briefing skills ask for an explicit 7-day window.

Canonical docs: https://app.focala.ai/docs/mcp.html

## What's in this folder

| Path | Purpose |
| --- | --- |
| `get-started/SKILL.md` | Free AI readiness scan before sign-in; connect a workspace only if they choose, then summarize available data before deeper workflows. |
| `weekly-pulse/SKILL.md` | Short weekly AI visibility pulse. |
| `ai-visibility-briefing/SKILL.md` | Period AI visibility briefing (mentions, citations, trends, share vs competitors, recommended actions). |
| `competitor-radar/SKILL.md` | Competitor movement and ranking changes on monitored prompts. |
| `competitor-gap-analysis/SKILL.md` | Where competitors are cited or mentioned and the brand is not; prompts to target. |
| `engine-scorecard/SKILL.md` | Per-engine visibility scorecard. |
| `missing-prompts/SKILL.md` | Brand-absent / competitor-present prompts and citation-gap domains via `get_visibility_gaps`. |
| `content-refresh/SKILL.md` | Content refresh priorities from recommendations, citations, and tracked pages. |
| `launch-tracker/SKILL.md` | Before/after visibility around a launch or campaign window. |
| `opportunity-planner/SKILL.md` | Content and prompt action plan; creates tasks or prompts only after the user confirms. |
| `ai-traffic-report/SKILL.md` | Traffic from AI assistants via stored Focala totals, live GA4, and a separate Search Console organic section. |
| `migrate-from-another-tool/SKILL.md` | Import prompts and competitors from another AI visibility tool after confirmation. |
| `chatgpt/visibility-briefing-instructions.md` | Short ChatGPT app / custom GPT instructions for the briefing skill. |
| `cursor/visibility-briefing.mdc` | Cursor rule (`.mdc`) for the briefing skill. |
| `starter-prompts.md` | Suggested starter prompts for directories and docs. |

Each `SKILL.md` uses the Anthropic Agent Skills format: YAML frontmatter with `name` and a `description` that says when to use the skill, then concise steps that call Focala tools by name, an expected output format, and edge cases (no data, not connected, GA4 or Search Console not linked, no write access).

## Install

### Claude Code (plugin)

This repository is packaged as a Claude Code plugin (see [`.claude-plugin/plugin.json`](../.claude-plugin/plugin.json)). From a machine with Claude Code:

```bash
claude plugin marketplace add Focala/mcp
claude plugin install focala@focala-mcp
```

Or load the checkout in place:

```bash
claude --plugin-dir /path/to/Focala/mcp
```

The plugin bundles the Agent Skills and declares the remote MCP server at `https://app.focala.ai/api/mcp` (HTTP / Streamable HTTP, OAuth). Sign in when Claude Code prompts you.

You can also copy any skill folder into a project `.claude/skills/` directory.

### Cursor

This repository is also packaged as a Cursor plugin (see [`.cursor-plugin/plugin.json`](../.cursor-plugin/plugin.json) and root [`mcp.json`](../mcp.json)):

- Install from the Cursor marketplace when listed, or develop from a local checkout under `~/.cursor/plugins/local`.
- Skills under `skills/*/SKILL.md` are discovered automatically; the remote MCP server is declared in `mcp.json`.
- Optionally copy `cursor/visibility-briefing.mdc` to `.cursor/rules/focala-visibility-briefing.mdc` in your project.

`alwaysApply` is `false` on the optional rule, so it runs when you @-mention it or the agent judges the description relevant.

### ChatGPT

- Paste `chatgpt/visibility-briefing-instructions.md` into the Focala ChatGPT app / custom GPT developer instructions.
- Use prompts from `starter-prompts.md` as defaults or examples.
- Prefer the [official Focala plugin](https://chatgpt.com/plugins/plugin_asdk_app_6aca7fd827c48191aba49164d37c054d), or a custom connector with `https://app.focala.ai/api/mcp`.

### Docs and directories

The prompts in `starter-prompts.md` are safe for public MCP docs and directory “example prompts” fields. They do not promise email sending. Prompt deletion (`delete_prompts`) and immediate analysis (`run_prompt_analysis`, which spends credits) are real write tools and are not starter-prompt examples.

## Tool notes the skills already work around

- Dates are `startDate` / `endDate` only (both or neither). There is no tool `period` enum. `nextPage` is a response field; pagination inputs are `page` / `limit`.
- `get_visibility` accepts only dates, `engineIds`, `categories`, and `granularity` — not breakdown filters. Position fields may appear when the server returns them.
- `get_visibility_breakdown` uses `promptIds` (array), not `promptId`.
- `get_visibility_gaps` and `get_share_of_voice` are newer read tools; if a connection does not advertise them yet, skills skip those sections instead of inventing data.
- `check_ai_readiness` is a free readiness check (`noauth`) with required input `url` (public http(s) URL or bare domain). Response may include `score`, `topFixes`, `lockedInsights`, and `unlock`.
- On `get_competitors`, row `key` is returned and passed back as `detailKey`.
- `get_sources` compare mode rejects `topicIds` / `tag` (and other mode-gated fields).
- `list_content` has no `contentId`; pass the GUID to `get_content_performance`.
- GA4 filters use `{dimension, values, matchType?, caseSensitive?}`; GSC filters use `{dimension, expression, operator?}`.
- `create_prompt` needs `text` + `idempotencyKey`; `update_prompt` needs `id`, `idempotencyKey`, `expectedUpdatedAt`.
- `get_task` takes only `taskId`; `list_assignees` takes only `page` / `limit`.
- Competitor writes on the live server are `create_competitors`, `update_competitor`, `delete_competitors`, and `review_discovered_competitor`. The migration skill calls `create_prompt` and `create_competitors` only after confirmation. Each competitor needs `name` and `domain`.
- `create_prompt` does not start an analysis run.
- `get_competitors` citation opportunities exclude social hosts; skills route those questions to `get_sources`.
- GA4 source names are not aliased; the traffic skill discovers live `sessionSource` values first.
- GA4 and Search Console may be unlinked (`not_configured`, `not_connected`, `property_missing`).
- Write tools are hidden for viewers and read-only connections, except `send_request_to_focala`, which is available to every authenticated role, including viewers.
