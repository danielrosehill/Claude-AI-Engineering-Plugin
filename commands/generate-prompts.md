---
description: Generate system prompts from variable combinations and templates in the prompt-factory workspace.
---

Assemble system prompts by combining variable dimensions through templates. Only applicable to prompt-factory workspaces.

## Steps

1. Confirm this is a prompt-factory workspace by checking for `variables/` and `templates/` directories. If either is missing, tell the user this command only applies in a prompt-factory workspace.

2. Read all variable dimension files from `variables/` and all templates from `templates/`.

3. If either is empty, suggest running `/ai-engineering:configure-variables` first.

4. Ask the user which generation mode to use:

   **Single prompt** — user selects specific options for each dimension:
   - Present each required dimension and its available options.
   - Let the user pick one option per dimension.
   - For optional dimensions, allow skipping.
   - Assemble with the chosen template.

   **Batch generation** — multiple combinations:
   - Ask which dimensions to vary and which to hold fixed.
   - Compute the full set of combinations (or a user-specified subset).
   - Show the total count before proceeding; warn if it exceeds 50.

   **Matrix generation** — full combinatorial:
   - Compute total combinations across all dimensions and options.
   - Display the count and ask for confirmation.

5. For each prompt to generate:
   1. Select the template (user-specified or default).
   2. For each placeholder in the template, substitute the selected option's snippet.
   3. Clean up the assembled text: no double blank lines, consistent paragraph spacing, natural reading flow.
   4. Save to `generated/` as a markdown file with frontmatter recording template, generation date, and variable selections.
   5. Name the file with a kebab-case combination of the key variable selections.

6. After generation:
   - Display a summary: number generated, variable matrix used.
   - Preview the first generated prompt or a user-selected sample.
   - Commit and push all new files.

7. If a file with the same variable combination already exists, ask whether to overwrite or skip.
