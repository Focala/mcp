# Suggested starter prompts

Use these in directory listings, the public MCP docs, the ChatGPT `defaultPrompt` list, and "try asking" examples. They match tools that exist today and do not promise email sending, prompt deletion, or an immediate monitoring run.

## MCP prompt names (prompts/list)

Clients that support MCP prompts can call these workflows (`prompts/get`). Args match live tools: `startDate` / `endDate` (`YYYY-MM-DD`, both or neither; no `period` enum). Omitting dates on range tools defaults to the last 30 complete UTC days; weekly pulse and briefing workflows should pass an explicit 7-day window when dates are omitted.

| Prompt | Optional args |
| --- | --- |
| `weekly-pulse` | `startDate`, `endDate`, `focus` |
| `ai-visibility-briefing` | `startDate`, `endDate`, `focus` |
| `competitor-radar` | `startDate`, `endDate`, `competitor`, `focus` |
| `competitor-gap-analysis` | `startDate`, `endDate`, `competitor`, `focus` |
| `engine-scorecard` | `startDate`, `endDate`, `focus` |
| `missing-prompts` | `startDate`, `endDate`, `competitor`, `focus` |
| `content-refresh` | `startDate`, `endDate`, `focus` |
| `launch-tracker` | `startDate`, `endDate`, `focus` |
| `opportunity-planner` | `startDate`, `endDate`, `focus` |
| `ai-traffic-report` | `startDate`, `endDate`, `focus` |

Helper skills without matching MCP prompt names: `get-started`, `migrate-from-another-tool`.

## Natural-language starters

Aligned with the skills and MCP prompts:

1. Help me get started with Focala: if I'm not signed in, check my site's AI readiness and offer a Focala trial with free credits; only connect my workspace if I choose to, then summarize what data is already available. *(→ `get-started`)*
2. Give me a short weekly AI visibility pulse for my brand. *(→ `weekly-pulse`)*
3. Give me a weekly AI visibility briefing for my brand: mentions, citations, trends, how I compare with competitors on monitored prompts, and what I should do next. *(→ `ai-visibility-briefing`)*
4. How has my brand's AI visibility changed over the last 30 days, and is the observation coverage strong enough to trust the change? *(→ `ai-visibility-briefing` with a 30-day `startDate`/`endDate`)*
5. Show a competitor radar: who gained or lost against us on monitored prompts recently? *(→ `competitor-radar`; optional `competitor`)*
6. Which competitors rank ahead of my brand on monitored prompts, and where are they cited in AI answers when we are not? Which prompts should I target? *(→ `competitor-gap-analysis`; optional `competitor`)*
7. Build an engine scorecard across ChatGPT, Claude, Perplexity, Gemini, and our other configured engines. *(→ `engine-scorecard`)*
8. Which prompts mention competitors when our brand is absent, and which citation-gap domains should we pursue? *(→ `missing-prompts`)*
9. Which pages or topics should we refresh for better AI visibility and citations? *(→ `content-refresh`)*
10. Track AI visibility around our latest launch: compare the week before and the week after. *(→ `launch-tracker`)*
11. What are my highest-priority content and prompt opportunities this week? Draft tasks and new monitored prompts, but do not create them until I confirm. *(→ `opportunity-planner`)*
12. Show my traffic from AI assistants in GA4 for the last 30 days, including landing pages, and separately summarize my Google Search Console organic performance. *(→ `ai-traffic-report`; live GA4/GSC calls need explicit `startDate`/`endDate`)*
13. I have a CSV export from another AI visibility tool — normalize and preview prompts and competitors to import into Focala, but do not create anything until I confirm. *(→ `migrate-from-another-tool`)*
14. Which monitored prompts had the biggest visibility gains or losses, and which engines drove those changes?
15. Which domains are cited most often in answers that mention my brand versus my top competitors?

The live ChatGPT plugin keeps three shorter defaults ("How has my brand's AI visibility changed over the last 30 days?", "Which competitors rank ahead of my brand on monitored prompts?", "What tasks are open in my Focala workspace?") and adds starters such as 3, 11, and 12 when the listing allows more than three.
