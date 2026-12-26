---
name: migrate-from-another-tool
description: Use when the user wants to import tracked prompts or competitors from another AI visibility, AEO, GEO or SEO monitoring tool (Peec AI, Profound, Otterly, Scrunch, AthenaHQ, or similar), pastes an export CSV or a list, or asks how to move AI search monitoring into Focala. Do not use this for a visibility briefing, gap analysis, or traffic report.
---

# Migrate prompts and competitors into Focala

Help the user bring monitored prompts and competitors from another AI visibility tool into the connected Focala workspace. Use only Focala MCP tools. Never invent prompts, competitors, or results that were not in the user's export or paste.

## Operating rules

- Call `get_workspace_context` first. One connection is one workspace. Read `canManage`, `role`, and `access` — they are real.
- Write tools used here require **manage** access and an **editor or admin** role. If the connection is view-only, still normalize and preview the import, then stop before writing. `send_request_to_focala` is the exception: every authenticated role, including viewers, can call it, and this skill does not use it to import data.
- **Never call** `create_prompt`, `update_prompt`, `create_competitors`, or any other competitor write until the user explicitly confirms the exact preview list. A draft or "looks good" without confirmation of which rows to create is not enough.
- `create_prompt` requires `text` and `idempotencyKey` (UUID). It does not start an analysis run; new prompts join the normal monitoring schedule. Immediate analysis is a separate tool, `run_prompt_analysis`, and this skill does not call it.
- `create_competitors` creates up to 25 tracked competitors. It requires `competitors` and `idempotencyKey`. Each item requires `name` and `domain`. Do not pass `category`, `size`, or `tag` unless the user confirmed a value in that field's enum (`category`: `head_to_head`, `enterprise_offering`, `unknown`; `size`: `startup`, `smb`, `enterprise`; `tag`: `head_to_head`, `enterprise_offering`, `indirect`, `adjacent`, `legacy`). Duplicate domains are skipped. If live `tools/list` does not include `create_competitors`, tell the user to add competitors in the Focala app after confirming the list, and only create prompts via `create_prompt`.
- Do not invent brand names, competitor domains, prompt text, tags, or categories. Skip blank, header, or unparseable rows and say what you skipped.
- Asking a question does not start a new monitoring run.
- If a tool returns an auth error, ask the user to sign in to Focala again.
- Do not email anyone. Do not call `delete_prompts` unless the user explicitly asks to remove prompts and confirms the list. Do not claim tools this server does not expose.

## Steps

1. **Context and permissions.** Call `get_workspace_context`. Note the brand, existing competitors if returned, and whether this connection can write.

2. **Collect the export.** Ask the user for a CSV export or a pasted list of prompts and/or competitors from the other tool (Peec AI, Profound, Otterly, Scrunch, AthenaHQ, or similar). Accept common columns such as prompt text, query, keyword, category, tags, competitor name, and competitor domain/URL. If the file is ambiguous, ask which columns map to prompt text and competitor identity.

3. **Normalize and dedupe.**
   - Trim whitespace; drop empty rows and header-only rows.
   - Treat prompt identity as the normalized prompt text (case-folded, collapsed whitespace).
   - Treat competitor identity as a normalized name and/or domain (strip protocol and trailing slash when a URL is present).
   - Call `list_prompts` (paginate with `page` / `limit`; `nextPage` is a response field only) and, if useful, `get_competitors` so you can mark rows that already exist in Focala.
   - Build three buckets: **new**, **already in Focala**, and **skipped** (unparseable or incomplete).

4. **Preview.** Show a confirmation table before any write:
   - Prompts to create (exact `text`, optional category/tags if present in the export)
   - Competitors to add (name and domain when available)
   - Rows skipped or already present, with reasons
   - Whether this connection can write
   Ask the user to confirm which rows to create. Do not proceed without that confirmation.

5. **Apply confirmed writes only** (manage access required).
   - For each confirmed new prompt: `create_prompt` with `text`, a fresh `idempotencyKey`, and only optional fields the user confirmed. Remind them that monitoring runs on the normal schedule.
   - For confirmed new competitors: call `create_competitors` with the confirmed `name` and `domain` values and one fresh `idempotencyKey`. If `tools/list` does not include `create_competitors`, give a short list the user can add in the Focala app and do not invent a write.
   - Stay under write rate limits. On conflict or duplicate errors, report the existing id and continue with the rest.
   - Do not call `update_prompt` unless the user asked to change an existing prompt and confirmed the new fields (`id`, `idempotencyKey`, `expectedUpdatedAt` from a fresh read).

6. **Receipt.** List created prompt ids and texts, competitor outcomes, failures, and anything left for the user to finish in the Focala app. Offer `get-started`, `weekly-pulse`, or `missing-prompts` as next steps once data exists.

## Output format

**Before confirmation:** import summary (source tool if named, counts of new / existing / skipped), the preview tables, and a clear statement that nothing has been created yet.

**After confirmation:** created ids, skipped items, permission blockers, and a short next-step suggestion.

## Edge cases

- **Not connected / auth error:** ask the user to reconnect at `https://app.focala.ai/api/mcp`.
- **No write access:** deliver the normalized preview only; do not pretend prompts or competitors were created.
- **Empty or unreadable export:** say what is missing and ask for a clearer CSV or paste; do not fabricate rows.
- **User asks to delete old prompts:** `delete_prompts` soft-deletes them after you list the prompts and the user confirms (`promptIds` and `idempotencyKey`; `dryRun=true` previews without deleting). Do not delete as part of an import unless they asked. **Email a migration report:** email is not available on this server.
