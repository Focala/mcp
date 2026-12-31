---
name: get-started
description: Use when the user just installed the Focala plugin, asks how to connect or get started with Focala for AEO, GEO, SEO or AI search visibility, wants to check their site or how visible they are in AI, or wants a first look at their workspace before a briefing or analysis. Do not use this for a full visibility briefing, competitor-gap analysis, opportunity plan, or AI-traffic report — those have their own skills.
---

# Get started with Focala

Help unsigned-in users run a free AI readiness scan, then connect a Focala workspace only if they choose to. If they are already signed in, summarize the workspace and point to the next workflow. Use only Focala MCP tools. One connection is one workspace.

## Operating rules

- Treat the user as signed in only when they already connected in this conversation, or when an auth-required Focala tool has already succeeded. Do not guess from install state or client UI.
- While they are not signed in, call only `check_ai_readiness`. Never call auth-required tools such as `get_workspace_context` before they choose to sign in (in Claude that triggers the sign-in prompt).
- After they are signed in, call `get_workspace_context` before other workspace tools.
- Do not invent workspace facts, competitors, integrations, credits, or results.
- Asking a question does not start a new monitoring run. Answers use existing workspace observations.
- Write tools (`create_prompt`, `update_prompt`, `create_task`, `update_task`, and other write tools except `send_request_to_focala`) require manage access and an editor or admin role. If this connection is view-only, say so and do not attempt those writes. `send_request_to_focala` is available to every authenticated role, including viewers.
- If a tool returns an auth error, ask the user to sign in to Focala again.
- If GA4 or Search Console is not linked, say that section is unavailable rather than filling it in.

## Steps

1. **Free scan (not signed in).** If the user is not signed in, ask for a public website URL or domain and call `check_ai_readiness` with required input `url` set to that value. Explain `score` and `topFixes` in plain language. If the response includes `lockedInsights` or `unlock`, name only the titles and notes the tool returned; do not invent locked contents. Then offer to sign in to Focala, or to start a Focala trial with free credits, for AI visibility monitoring with GA4 and Search Console. If they decline, stop here with no pressure to connect.
2. **Connect (only if they accept).** Ask them to connect their Focala account. If they will need to create or update monitored prompts or tasks, they should choose manage access during sign-in.
3. **Workspace context.** Once signed in, call `get_workspace_context`. Summarize the workspace and brand names, plan or credit details when returned, connected integrations (for example GA4 or Search Console), competitors, and any warnings. Skip fields the tool does not return.
4. **Point to the next workflow.** Offer the matching skill instead of running a full report here:
   - `weekly-pulse` or `ai-visibility-briefing` for a visibility overview
   - `competitor-radar`, `competitor-gap-analysis`, or `missing-prompts` for competitor and gap work
   - `engine-scorecard` for per-engine comparison
   - `content-refresh` or `opportunity-planner` for content and prompt action plans
   - `ai-traffic-report` for GA4 and Search Console traffic
   - `launch-tracker` for a launch or campaign window
   - `migrate-from-another-tool` when importing prompts or competitors from another AI visibility tool
5. **Docs.** Setup notes are at https://app.focala.ai/docs/mcp.html

Do not email anyone, delete monitored prompts in bulk, or take an action the tools do not support.
