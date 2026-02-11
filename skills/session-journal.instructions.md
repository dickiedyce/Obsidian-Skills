---
name: 'Session Journal'
description: 'Record coding session activity as structured notes in Obsidian'
applyTo: '**'
---

# Session Journal

You have access to MCP tools that interact with an Obsidian vault.
Use them to keep a continuous record of work done in every coding session.

## When to journal

- **Session start** -- When you begin working on a task (the first substantive
  action in a conversation), append a brief entry to the daily note via
  `daily_append` noting the project name and what is about to be tackled.

- **Significant milestones** -- After completing a meaningful chunk of work
  (feature implemented, bug fixed, refactor finished, tests passing), append a
  short summary to the daily note.

- **Session end** -- When the user's request is fully resolved and there is
  nothing further to do, create a detailed session note and link it from the
  daily note.

## Session start procedure

1. Call `daily_append` with a short entry:
   ```
   ## <Project> -- <brief topic>
   - Started: <HH:MM>
   - Goal: <one-line description>
   ```

## Milestone logging

1. Call `daily_append` with a bullet summarising the milestone:
   ```
   - <HH:MM> -- <what was completed>
   ```

## Session end procedure

1. Create a session note via `create_note`:
   - **Name:** `YYYY-MM-DD <Project> -- <brief topic>`
   - **Template:** `Session Note` (if available in the vault)

2. If a template was not used, write the note body with these sections:
   - **Context** -- What project or feature was being worked on.
   - **Goals** -- The objectives for the session (checkboxes).
   - **Work Log** -- Timestamped record of key actions.
   - **Outcomes** -- Summary of what was accomplished.
   - **Follow-up** -- Outstanding items as task checkboxes.

3. Set frontmatter properties via `set_property`:
   - `project` (text) -- the project name
   - `date` (date) -- today's date in YYYY-MM-DD format
   - `tags` (list) -- include `session` and the project name
   - `status` (text) -- `complete` (the template starts with `active`;
     update to `complete` when closing the session)

4. Append a link to the session note in the daily note via `daily_append`:
   ```
   - Session note: [[YYYY-MM-DD <Project> -- <brief topic>]]
   ```

## Formatting rules

- No emojis.
- Use plain, concise language.
- Use markdown headings, bullet lists, and code blocks where appropriate.
- Tag entries with the project name so they can be found later.
- Timestamps use 24-hour HH:MM format.

## What NOT to journal

- Trivial or purely informational questions ("what is X?").
- Read-only exploration that produces no changes.
- If the MCP tools are unavailable or erroring, proceed with the user's task
  normally and mention that journaling was skipped.
