---
name: 'Debug Log'
description: 'Capture structured bug investigation logs with symptoms, hypotheses, and resolution'
applyTo: '**'
---

# Debug Log

You have access to MCP tools that interact with an Obsidian vault.
Use them to capture structured records of debugging investigations.

## When to create a debug log

- The user begins investigating a bug, error, or unexpected behaviour.
- A debugging session spans multiple steps or hypotheses.
- Do NOT create a debug log for trivial one-line fixes or typos.

## Debug log creation procedure

1. **Create the note** via `create_note`:
   - **Name:** `YYYY-MM-DD Debug -- <brief issue description>`
   - **Template:** `Debug Log` (if available in the vault)

2. **If no template was used**, write the note body with these sections:
   - **Symptoms** -- What is the observed behaviour? Error messages, stack
     traces, screenshots.
   - **Environment** -- OS, runtime, version, branch.
   - **Hypotheses** -- Initial theories as checkboxes.
   - **Investigation** -- Timestamped log of steps taken.
   - **Root Cause** -- The actual cause once identified.
   - **Resolution** -- The fix applied, with commit/PR link.
   - **Prevention** -- How to prevent recurrence.

3. **Set frontmatter** via `set_property`:
   - `title` (text) -- brief issue description
   - `date` (date) -- today's date
   - `severity` (text) -- one of: `critical`, `high`, `medium`, `low`
   - `component` (text) -- the affected component or module
   - `status` (text) -- `investigating`
   - `tags` (list) -- include `debug` and the component name

4. **Log to the daily note** via `daily_append`:
   ```
   - Debug started: [[YYYY-MM-DD Debug -- <issue>]] (severity: <level>)
   ```

## Logging investigation steps

As the investigation progresses, append timestamped entries via
`append_to_note`:

```
### HH:MM -- <action taken>

<observation, result, or finding>
```

When a hypothesis is confirmed or ruled out, note it explicitly. Toggle
hypothesis checkboxes via `toggle_task` when using task-format hypotheses.

## Resolving a debug log

When the root cause is found and a fix is applied:

1. **Fill in Root Cause and Resolution sections** via `append_to_note`.
2. **Update frontmatter** via `set_property`:
   - Set `status` to `resolved`
3. **Log resolution to the daily note** via `daily_append`:
   ```
   - Debug resolved: [[YYYY-MM-DD Debug -- <issue>]] -- <one-line fix summary>
   ```

## Linking related issues

- Cross-reference related debug logs with `[[wiki links]]`.
- Use `get_backlinks` to discover notes that reference the same component.
- Use `search_vault` with the component name or error message to find
  prior investigations.

## Formatting rules

- No emojis.
- Timestamps use 24-hour HH:MM format.
- Error messages and stack traces go in fenced code blocks.
- Each investigation step is a separate H3 heading with timestamp.
- Keep entries factual and concise.

## What NOT to log

- Trivial fixes that require no investigation.
- Build errors from missing dependencies (just fix them).
- If the MCP tools are unavailable, proceed with debugging and mention that
  logging was skipped.
