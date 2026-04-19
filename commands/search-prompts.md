---
description: Search across the prompt library or factory for prompts matching a query (keyword, tag, category, or use case).
---

Search prompts in the current workspace. Works in both the `prompt-library` and `prompt-factory` variants.

## Steps

1. Take the user's query. It may be a keyword, a tag, a category name, a use-case description, or a natural-language question.

2. Determine the search scope:
   - **prompt-library**: all markdown files under `prompts/` and `categories/`.
   - **prompt-factory**: all markdown files under `generated/`, plus `templates/` and `variables/` when the query is about building blocks.

3. Search filenames, frontmatter (title, tags, category, models, variable selections), and body text.

4. Present results grouped by category (library) or by template / variable combination (factory). For each match show:
   - File path relative to the repo root
   - Title (from frontmatter)
   - Category/tags or variable selections
   - A brief description (first paragraph of the body or the `description` frontmatter field)

5. Prioritisation:
   - Exact tag matches rank above title matches.
   - Title matches rank above body matches.
   - Category name matches surface the whole category as a result.

6. If there are many results, show the top 10 and offer to expand, narrow, or refine the query.

7. If there are no results:
   - Suggest related tags or categories actually present in the workspace.
   - Propose browsing the folder structure if the query is exploratory.

8. Offer to display the full text of any matched prompt, or to pipe a match into `/ai-engineering:eval-prompt`.
