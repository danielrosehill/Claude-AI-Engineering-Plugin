---
description: Generate or refresh a browsable catalog of all prompts in the current workspace (library or factory).
---

Build a catalog of every prompt in the workspace, grouped by category, with a tag index.

## Steps

1. Detect the workspace variant:
   - **prompt-library**: scan `prompts/` recursively. Parse YAML frontmatter from every markdown file.
   - **prompt-factory**: scan `generated/` recursively for assembled prompts; also list `variables/` dimensions and `templates/` available.
   - **Neither**: tell the user no workspace structure was found and suggest `/ai-engineering:new-workspace`.

2. Build the catalog document organized by category (library) or by template used (factory).

   For each entry include:
   - Title
   - File path relative to the repo root
   - Tags (library) or variable selections (factory)
   - Difficulty, version, last updated date

3. Prepend a summary section:
   - Total number of prompts
   - Number of categories / unique templates
   - All tags in use, sorted alphabetically
   - Date range (earliest created → most recent updated)
   - Catalog generated date

4. Append a tag index — every tag followed by the titles of prompts that use it.

5. For the factory variant, also include:
   - The variable matrix: each dimension and its option count.
   - Combinations covered vs. total possible (coverage percentage).

6. Write the catalog to `CATALOG.md` at the repo root. Overwrite any existing catalog.

7. Commit with a message like `Update prompt catalog` and push.

8. Report to the user: total prompts, categories/templates, tag count, and the path to the catalog.
