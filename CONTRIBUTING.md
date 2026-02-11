# Contributing to Obsidian Skills

Contributions are welcome. This document covers the conventions used in this
project so that new skills and templates stay consistent with the existing set.

## Adding a new skill

1. Create `skills/<name>.instructions.md` with YAML frontmatter containing
   `name`, `description`, and `applyTo: '**'`.
2. Follow the structure used by existing skills:
   - **When to activate** -- trigger conditions and exclusions.
   - **Procedure** -- numbered steps referencing MCP tool names.
   - **Formatting rules** -- naming conventions, frontmatter schema, style.
   - **What NOT to capture** -- explicit exclusions.
3. Create a matching Obsidian template in `vault-template/Templates/`.
4. If the note type is queryable, create a `.base` file in
   `vault-template/Bases/`.
5. Update the tables in `README.md`.

## Skill conventions

- No emojis in instructions or templates.
- Tool names are referenced as inline code (e.g., `create_note`).
- Frontmatter schemas should be explicit about property names, types, and
  allowed values.
- Every skill must document its full lifecycle (create, update, close/resolve).
- Every skill must include a "What NOT to capture" section.
- Templates must use Obsidian's `{{date}}`, `{{time}}`, `{{title}}` variables
  where appropriate.

## Template conventions

- Frontmatter fields that require user input should have empty values (not
  template variables) so they render as blank in Obsidian.
- Section headings use `##` for top-level sections and `###` for sub-sections.
- Placeholder guidance goes in HTML comments (`<!-- ... -->`).
- Task checkboxes (`- [ ]`) are used for items that should be trackable.

## Base conventions

- Filter by tag using `file.hasTag("<tag>")`.
- Include an "All" view as the first view.
- Add filtered views for each meaningful status value.
- Use `displayName` for all properties shown in views.

## Commit messages

Use conventional commits: `feat:`, `fix:`, `docs:`, `chore:`.

## Testing

- Verify templates render correctly in Obsidian (create a test note from each).
- Verify base files load and display data in Obsidian Bases.
- Verify skill instructions produce the expected notes when used with an LLM
  and the Obsidian-TS-MCP server.
