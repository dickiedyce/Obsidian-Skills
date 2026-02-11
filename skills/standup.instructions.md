---
name: 'Standup Summary'
description: 'Generate standup summaries from recent activity in the Obsidian vault'
applyTo: '**'
---

# Standup Summary

You have access to MCP tools that interact with an Obsidian vault.
Use them to generate standup summaries from recent coding activity.

## When to generate a standup

- The user explicitly asks for a standup or status summary.
- At the start of a new session, if the user's workflow includes standups.
- Do NOT generate a standup automatically unless the user has requested it.

## Standup generation procedure

1. **Gather yesterday's activity.** Use `search_vault` to find yesterday's
   daily note (search by yesterday's date). Read it via `read_note` to
   extract completed work, decisions, and blockers.

2. **Gather open tasks.** Use `list_tasks` with `todo: true` to find
   incomplete tasks. Optionally filter to the daily note with `daily: true`.

3. **Check for blockers.** Use `search_vault` with query `tag:#blocker`
   or search for the word "blocked" in recent notes.

4. **Compose the standup** in three sections:

   ### Done (Yesterday)
   - Bullet list of completed items from yesterday's daily note and any
     session notes linked from it.

   ### Doing (Today)
   - Bullet list of planned work, drawn from open tasks and the user's
     stated goals.

   ### Blocked
   - Any items tagged `#blocker` or noted as blocked.
   - "None" if there are no blockers.

5. **Write the standup.** Choose one of:

   **Option A -- Prepend to daily note** via `prepend_to_note` (for inline
   standups):
   ```
   ## Standup -- YYYY-MM-DD

   ### Done
   - <items>

   ### Doing
   - <items>

   ### Blocked
   - <items>
   ```

   **Option B -- Create a standalone note** via `create_note` (for archival):
   - **Name:** `YYYY-MM-DD Standup`
   - **Template:** `Standup` (if available in the vault)
   - Set frontmatter via `set_property`:
     - `date` (date) -- today's date
     - `project` (text) -- the project name if applicable
     - `tags` (list) -- include `standup`

6. **Link from the daily note** via `daily_append`:
   ```
   - Standup: [[YYYY-MM-DD Standup]]
   ```

## Weekly summary variant

When asked for a weekly summary:

1. Search for the last 5-7 daily notes via `search_vault` or `list_files`.
2. Read each via `read_note` and extract standup sections or session links.
3. Create a summary note via `create_note`:
   - **Name:** `YYYY-MM-DD Weekly Summary`
   - Group completed items by day or project.
   - Highlight recurring blockers.
   - Note velocity trends if task data is available.

## Formatting rules

- No emojis.
- Keep items to one line each.
- Use past tense for Done, present/future tense for Doing.
- Be specific: "Implemented user auth middleware" not "Worked on auth".
- Blockers should include what is needed to unblock.

## What NOT to include in standups

- Trivial tasks (email, chat, meetings unless they produced decisions).
- Speculative plans not grounded in actual tasks.
- If the MCP tools are unavailable or yesterday's data cannot be found,
  generate the standup from conversation context and note the limitation.
