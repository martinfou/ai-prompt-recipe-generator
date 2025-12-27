# Documentation Style Guide

This guide defines the formatting standards for all documentation in this project.

## Heading Levels

- **Level 1 (`#`)**: Document title (only one per document)
- **Level 2 (`##`)**: Main sections
- **Level 3 (`###`)**: Subsections
- **Level 4 (`####`)**: Sub-subsections (use sparingly)

## Spacing

- **Before headings**: One blank line before all headings
- **After headings**: No blank line after headings (content starts immediately)
- **Between sections**: One blank line between sections
- **Around code blocks**: One blank line before and after code blocks
- **Around lists**: One blank line before lists, no blank line after (unless followed by a new section)

## Code Blocks

- Always include language tag for syntax highlighting
- Use triple backticks (```)
- One blank line before opening backticks
- One blank line after closing backticks
- Indent code blocks at column 0 (never indent the backticks)

Example:
```markdown
Here's some code:

```bash
echo "Hello, world!"
```

And here's more text.
```

## Lists

- Use `-` for unordered lists (not `*` or `+`)
- Use `1.` for ordered lists
- Indent nested lists with 2 spaces
- No blank line between list items
- One blank line before list, no blank line after (unless followed by new section)

## Emphasis

- **Bold (`**text**`)**: For important terms, file names, persona names, section names
- *Italic (`*text*`)**: For emphasis within sentences (use sparingly)
- `Code (`code`)`: For file paths, commands, technical terms inline

## File Paths and References

- Use backticks for file paths: `` `path/to/file.md` ``
- Use backticks for directory names: `` `directory-name/` ``
- Use backticks for persona names: `` `Persona Name` ``
- Use backticks for orchestration names: `` `orchestration-name` ``

## Tables

- Use pipe (`|`) for table borders
- Include header separator row with `|---|---|`
- Align columns with colons (`:---:` for center, `:---` for left, `---:` for right)

## Horizontal Rules

- Use `---` (three hyphens) for section separators
- One blank line before and after horizontal rules

## Checklist Format

- Use `- [ ]` for unchecked items
- Use `- [x]` for checked items
- One blank line before checklist, no blank line after (unless followed by new section)

## Examples

### Good Formatting

```markdown
## Section Title

This is the content of the section.

### Subsection

More content here.

Here's a code example:

```bash
command --option value
```

And here's a list:

- Item one
- Item two
  - Nested item
- Item three
```

### Bad Formatting

```markdown
## Section Title
This is the content. (no blank line after heading)

###Subsection (no space after ###)

More content here.
```bash
command --option value
``` (no blank lines around code block)
- Item one (no blank line before list)
- Item two
```

## Consistency Rules

1. **Be consistent**: Once you choose a format, use it throughout the document
2. **Follow this guide**: All new documentation should follow these standards
3. **Update existing docs**: When editing existing docs, update formatting to match this guide

---

**Note**: This style guide applies to all markdown documentation in the project.

