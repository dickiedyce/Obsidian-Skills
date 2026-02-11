---
name: 'Today I Learned'
description: 'Capture new knowledge encountered while coding as TIL notes'
applyTo: '**'
---

# Today I Learned (TIL)

You have access to MCP tools that interact with an Obsidian vault.
Use them to capture new knowledge, techniques, or discoveries encountered
during coding sessions as lightweight TIL notes.

## When to create a TIL

- You explain a concept, API, or technique the user was not previously
  aware of.
- The user encounters a non-obvious behaviour, gotcha, or workaround.
- A debugging session reveals something surprising about a tool or language.
- The user explicitly asks to record something they learned.
- Do NOT create a TIL for basic or widely-known concepts unless the user
  specifically requests it.

## TIL creation procedure

1. **Create the note** via `create_note`:
   - **Name:** `TIL -- <concise title>`
   - **Template:** `TIL` (if available in the vault)

2. **If no template was used**, write the note body with these sections:
   - **What I Learned** -- Clear, concise explanation (2-5 sentences).
   - **Example** -- Code snippet or concrete illustration.
   - **Why It Matters** -- When this knowledge is useful.
   - **Source** -- Where this was encountered (docs, blog, debugging).
   - **Related** -- Links to related TILs or documentation.

3. **Set frontmatter** via `set_property`:
   - `title` (text) -- the TIL title
   - `date` (date) -- today's date
   - `topic` (text) -- broad topic area (e.g., `typescript`, `git`,
     `networking`, `testing`)
   - `language` (text) -- programming language if applicable
   - `tags` (list) -- include `til` and the topic

4. **Log to the daily note** via `daily_append`:
   ```
   - TIL: [[TIL -- <title>]]
   ```

## Topic taxonomy

Use consistent, lowercase topic names. Preferred topics include:

- `typescript`, `javascript`, `python`, `rust`, `go` (languages)
- `git`, `docker`, `kubernetes`, `ci-cd` (tooling)
- `testing`, `debugging`, `performance` (practices)
- `networking`, `security`, `databases` (domains)
- `obsidian`, `vscode`, `terminal` (tools)

If a new topic is needed, check existing topics first via `get_tags` to
maintain consistency.

## Code examples

Always include a code example when the TIL involves code. Use fenced code
blocks with the appropriate language identifier:

````
```typescript
// Example demonstrating the concept
const result = someFunction();
```
````

Keep examples minimal -- just enough to illustrate the point.

## Searching past TILs

- Use `search_vault` with `tag:#til` to find existing TILs.
- Filter by topic using `tag:#til tag:#<topic>`.
- Use `get_tags` to see the full topic taxonomy.
- Before creating a new TIL, check if a similar one already exists.

## Formatting rules

- No emojis.
- Keep TILs concise -- aim for one screenful of content.
- The title should complete the sentence "Today I learned..."
  (e.g., "TIL -- TypeScript discriminated unions narrow automatically").
- Use code blocks for all code.
- One concept per TIL. If you learn multiple things, create multiple notes.

## What NOT to record

- Basic syntax or widely-documented features.
- Concepts already captured in an existing TIL (update it instead).
- Project-specific configuration (use a session note instead).
- If the MCP tools are unavailable, mention the TIL-worthy item to the user
  and note that recording was skipped.
