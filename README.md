# Focala MCP server: AEO, GEO & SEO AI search visibility

<p align="center">
  <img src="assets/focala-icon-400.png" alt="Focala" width="120" height="120" />
</p>

Official docs and setup for the Focala MCP server — AI search visibility for Answer Engine Optimization (AEO), Generative Engine Optimization (GEO) and SEO: brand mentions and citations in ChatGPT, Claude, Perplexity, Gemini and Google AI Overviews, plus GA4, Search Console and buyer insights in Claude, Cursor, ChatGPT and more.

## What it is

[Focala](https://focala.ai) is the AI Visibility / AI Search Optimization platform for AEO (Answer Engine Optimization), GEO (Generative Engine Optimization) and SEO. It helps brands get discovered, cited and recommended across ChatGPT, Perplexity, Claude, Gemini, Google AI Overview and other AI answer engines — tracking LLM visibility, AI citations, share of voice and competitor benchmarking alongside traditional search.

Its MCP server is a **hosted remote server** (Streamable HTTP) at:

```text
https://app.focala.ai/api/mcp
```

Connect ChatGPT, Claude, Perplexity, Gemini, Grok, Cursor or any MCP client and get AI search analytics for AEO, GEO and AI SEO in one place — brand visibility, competitor comparisons, cited sources, content opportunities, AI referral traffic, GA4, Search Console and buyer insights. Auth is **OAuth 2.0 authorization code + PKCE (S256)**. There is no API key, nothing to install, and no npx / npm / Docker package. Add the URL in your client, sign in, and pick one Focala workspace per connection. A Focala account is required.

## What you can do

Ask in plain language once connected, for example:

- How often does our brand appear in AI answers, and how has our AI Visibility Score changed?
- Which competitors are cited instead of us in ChatGPT, Claude, Perplexity or Google AI Overview?
- Which domains and pages are the cited sources driving share of voice?
- Which pages get the most AI referral traffic in GA4 this month?
- Which Search Console queries lost clicks while impressions grew?
- What content should we create next for AEO and AI SEO?
- Which prompts mention competitors when our brand is absent?

## Setup

Use this single URL everywhere:

```text
https://app.focala.ai/api/mcp
```

### Claude (claude.ai / Claude Desktop)

Open **Connectors** (under Customize or Settings, depending on the client), choose **Add custom connector**, paste `https://app.focala.ai/api/mcp`, then sign in when prompted.

**Claude Code:**

```bash
claude mcp add --transport http focala https://app.focala.ai/api/mcp
```

### Cursor

Add to `~/.cursor/mcp.json` (or a project `.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "focala": {
      "url": "https://app.focala.ai/api/mcp"
    }
  }
}
```

Cursor prompts you to sign in.

### VS Code

Add to `.vscode/mcp.json`:

```json
{
  "servers": {
    "focala": {
      "type": "http",
      "url": "https://app.focala.ai/api/mcp"
    }
  }
}
```

### ChatGPT

Use the [official Focala plugin](https://chatgpt.com/plugins/plugin_asdk_app_6aca7fd827c48191aba49164d37c054d), or a custom connector with `https://app.focala.ai/api/mcp` where developer mode / custom connectors are available.

### Other remote-MCP clients

Any client that supports **Streamable HTTP** and **OAuth** can use `https://app.focala.ai/api/mcp`.

## Skills

Customer Agent Skills and client helpers live under [`skills/`](skills/). Each skill calls only the tools listed below. Matching MCP prompts (`prompts/list` / `prompts/get`) use optional `startDate` / `endDate` (YYYY-MM-DD, both or neither; no `period` enum), `focus`, and `competitor` where noted. Briefings and weekly pulses without dates should pass an explicit 7-day window; other range tools default to the last 30 complete UTC days when dates are omitted. GA4 and Search Console tool calls always require both dates.

| Skill / MCP prompt | One-liner |
| --- | --- |
| [`get-started`](skills/get-started/SKILL.md) | Free AI readiness scan before sign-in; connect a workspace only if they choose, then summarize available data for AEO, GEO and SEO work. |
| [`weekly-pulse`](skills/weekly-pulse/SKILL.md) | Short weekly AI visibility pulse for AEO, GEO and SEO (lighter than a full briefing). |
| [`ai-visibility-briefing`](skills/ai-visibility-briefing/SKILL.md) | Period AI search visibility briefing for AEO, GEO and SEO: mentions, citations, trends, share of voice vs competitors, next actions. |
| [`competitor-radar`](skills/competitor-radar/SKILL.md) | Competitor movement and ranking changes on monitored prompts. |
| [`competitor-gap-analysis`](skills/competitor-gap-analysis/SKILL.md) | Where competitors are cited or mentioned in AI answers and your brand is not; prompts to target for AEO, GEO and SEO. |
| [`engine-scorecard`](skills/engine-scorecard/SKILL.md) | Per-engine visibility scorecard across configured answer engines. |
| [`missing-prompts`](skills/missing-prompts/SKILL.md) | Prompts where competitors are mentioned but the brand is not, plus citation-gap domains (`get_visibility_gaps`). |
| [`content-refresh`](skills/content-refresh/SKILL.md) | Pages and topics to refresh for AI visibility, citations, AEO, GEO and SEO. |
| [`launch-tracker`](skills/launch-tracker/SKILL.md) | Before/after visibility around a launch or campaign window. |
| [`opportunity-planner`](skills/opportunity-planner/SKILL.md) | Content and prompt action plan; writes prompts/tasks only after you confirm. |
| [`ai-traffic-report`](skills/ai-traffic-report/SKILL.md) | AI-assistant referral traffic (Focala + GA4) with a separate Search Console organic section. |
| [`migrate-from-another-tool`](skills/migrate-from-another-tool/SKILL.md) | Import prompts and competitors from another AI visibility tool after confirmation. |

**Install**

- **Claude Code:** `claude plugin marketplace add Focala/mcp` then `claude plugin install focala@focala-mcp`, or `claude --plugin-dir` on a checkout. The plugin bundles the skills and the remote MCP server.
- **Cursor:** install from the marketplace plugin (see [`.cursor-plugin/plugin.json`](.cursor-plugin/plugin.json) and root [`mcp.json`](mcp.json)), or connect MCP as above and use the `skills/*/SKILL.md` folders. Optional rule: [`skills/cursor/visibility-briefing.mdc`](skills/cursor/visibility-briefing.mdc).
- **ChatGPT:** paste [`skills/chatgpt/visibility-briefing-instructions.md`](skills/chatgpt/visibility-briefing-instructions.md) into app / GPT instructions; use [`skills/starter-prompts.md`](skills/starter-prompts.md) for examples.

See [`skills/README.md`](skills/README.md) for packaging details.

## Tools (65)

The hosted server exposes 65 tools (exact set can grow as the server ships new capabilities). Prefer `tools/list` on a live connection when you need the current inventory.

### Read tools

Available to any authorized role on the connection, except `get_integration_connect_link` (admin only):

| Tool | Description |
| --- | --- |
| `get_workspace_context` | Connected workspace, permissions, brand context, and available filters |
| `get_visibility` | Brand visibility time series with previous-period comparison (may include position when the server returns it) |
| `get_visibility_breakdown` | Breakdown by prompt, engine, category, and competitors |
| `get_visibility_gaps` | Prompts where competitors are mentioned but the brand is not, plus citation-gap domains |
| `get_share_of_voice` | Share-of-voice style comparison on monitored prompts when the server exposes it |
| `get_coverage_health` | Observation coverage, freshness, and missing data |
| `get_competitors` | Competitor rankings and details |
| `get_sources` | Cited domains and pages: list, compare, or inspect |
| `list_prompts` | Monitored prompts, tags, and observed answers |
| `get_evidence` | Supporting evidence for prompt runs |
| `list_recommendations` | Recommendations, reasoning, and estimated impact |
| `get_buyer_insights` | Themes, objections, and excerpts from buyer conversations (not contact-level data) |
| `list_content` | Tracked content pages |
| `get_content_performance` | Content pickup and traffic metrics |
| `get_traffic` | AI referral, organic, and Search Console totals |
| `get_ga4_report` | Live GA4 rows from the workspace property |
| `get_search_console_report` | Finalized Search Console rows |
| `list_tasks` | Organization tasks |
| `get_task` | One task and its current version |
| `list_assignees` | Eligible assignees, names, and IDs |
| `check_ai_readiness` | Free AI readiness check for a public `url` (`noauth`); may return `score`, `topFixes`, `lockedInsights`, and `unlock` |
| `get_my_requests` | List this workspace's requests with status (`open` / `in progress` / `shipped` / `closed`) and any updates from the Focala team; optional `status` filter |
| `get_prompt_competitor_comparison` | Per monitored prompt, brand vs tracked competitors (mentions, visibility, average position), flagging where a competitor beats you |
| `list_discovered_competitors` | Auto-discovered competitor candidates awaiting review |
| `list_prompt_suggestions` | Pending AI-generated prompt suggestions |
| `get_task_artifacts` | Content-generation artifact runs and artifacts for a task |
| `list_owned_channels` | Owned social/profile channels and owned hosts |
| `get_billing_summary` | Credit balance, plan name, allotment, and a manage-billing URL |
| `list_focus_areas` | Focus areas (topic groups) and classification progress |
| `get_content_guidelines` | Workspace content guidelines |
| `list_brand_aliases` | Brand/entity aliases used in response analysis |
| `get_integrations` | GA4 and Search Console connection status |
| `get_integration_connect_link` | Settings deep link to connect GA4 or Search Console (admin only) |
| `list_integration_targets` | Available GA4 properties or Search Console sites to select |

When the Focala team posts an update on a request, it shows up as one short line on your next Focala tool result (not a real-time push notification).

### Write tools

Require manage access on the connection plus an editor or admin role (some, such as focus areas and integration selection, are admin only), except `send_request_to_focala` (available to every role, including viewers):

| Tool | Description |
| --- | --- |
| `create_prompt` | Create a monitored prompt |
| `update_prompt` | Update a prompt and/or replace its tags |
| `create_task` | Create and optionally assign a task |
| `update_task` | Update task details, assignment, or status |
| `send_request_to_focala` | Send a bug report, feature request, or question to the Focala team (`type`: bug, feature, or question; `title`; `details`; optional related tool or page). Workspace name and domain are attached automatically; no personal details collected. Returns a short confirmation with a request id. Available to every role, including viewers |
| `update_workspace_settings` | Update workspace brand settings (role limits apply) |
| `create_competitors` | Add up to 25 tracked competitors |
| `update_competitor` | Update a tracked competitor, including hiding it from reports |
| `delete_competitors` | Soft-delete tracked competitors (asks for confirmation first) |
| `review_discovered_competitor` | Promote, ignore, or restore a discovered competitor |
| `bulk_update_prompts` | Bulk-update category, geolocation, or tags on up to 100 prompts |
| `delete_prompts` | Soft-delete monitored prompts (asks for confirmation first) |
| `review_prompt_suggestion` | Approve or discard a prompt suggestion |
| `run_prompt_analysis` | Queue immediate analysis for 1–10 prompts (spends credits; requires `confirmCreditSpend=true`) |
| `skip_recommendations` | Skip (dismiss) recommendations |
| `reactivate_recommendation` | Reactivate a skipped recommendation |
| `resolve_technical_issue` | Re-scan a technical SEO, headline, schema, or content-refresh issue and mark it resolved only if fixed |
| `track_content` | Track owned content URLs |
| `update_tracked_content` | Update a tracked content URL, title, or status |
| `delete_task` | Delete a task (asks for confirmation first) |
| `create_owned_channels` | Add owned social/profile channels |
| `update_owned_channel` | Update an owned channel |
| `delete_owned_channels` | Delete owned channels (asks for confirmation first) |
| `create_focus_area` | Create a focus area (admin only) |
| `update_focus_area` | Update a focus area (admin only) |
| `update_content_guidelines` | Save content guidelines |
| `review_brand_alias` | Accept or reject a brand alias |
| `create_audience_profile` | Create an audience profile (ICP) |
| `update_audience_profile` | Update an audience profile |
| `delete_audience_profile` | Delete an audience profile (asks for confirmation first) |
| `select_integration_target` | Save the GA4 property or Search Console site selection (admin only) |

Writes require an **`idempotencyKey`**. Updates need the record's latest **`expectedUpdatedAt`**.

## Limits

- **60** non-write requests and **10** write calls per connection per minute
- **300** requests per workspace per minute
- Over limit: HTTP **429** with `Retry-After: 60`
- Payload cap: **128 KiB**

## Integrations

These connect inside Focala (they are not separate MCP servers): GA4, Google Search Console, and other workspace integrations configured in the Focala app.

## Links

- [Docs](https://app.focala.ai/docs/mcp.html)
- [Setup guide](https://focala.ai/guides/connect-ai-assistants-focala-mcp)
- [Website](https://focala.ai)
- [Support](https://focala.ai/contact)
- [Privacy](https://focala.ai/privacy-policy)
- [Terms](https://focala.ai/tos)

## MCP Registry metadata

This repository includes [`server.json`](server.json) for MCP Registry listings (`name`: `ai.focala/mcp`).

## License

The documentation and configuration snippets in this repository are MIT licensed (see [LICENSE](LICENSE)). The Focala service and the MCP server itself are proprietary and are not covered by this license; use of the service is subject to the [Focala terms of service](https://focala.ai/tos).
