---
description: Define or edit variable dimensions used by the prompt-factory workspace.
---

Manage the variable dimensions that the `prompt-factory` workspace uses to assemble prompts. Only applicable to prompt-factory workspaces.

## Steps

1. Confirm this is a prompt-factory workspace by checking for a `variables/` directory. If it's missing, tell the user this command only applies inside a prompt-factory workspace and suggest `/ai-engineering:new-workspace <name> --variant=prompt-factory`.

2. Read all existing YAML files in `variables/` to understand the current dimension set.

3. Ask the user what they want to do:
   - **Add a new dimension** — create a new YAML file with dimension name, description, required flag, and initial options.
   - **Add options to an existing dimension** — append new named options with labels and snippets.
   - **Edit an existing option** — modify label or snippet text.
   - **Remove an option** — delete (warn if any `generated/` prompt references it).
   - **Remove a dimension** — delete the file (warn if any template references it).
   - **Review all dimensions** — print a summary table of dimensions and option counts.

4. When creating or editing options:
   - Snippet text must be self-contained and read naturally when inserted into a larger prompt.
   - Option keys are kebab-case.
   - Labels are human-readable title case.
   - Snippets use second person ("You are...") for model-directed instructions, imperative mood for behavioral rules.
   - Never use emojis.

5. After changes:
   - Validate YAML structure of every touched file.
   - Check that every template referencing a modified dimension still has valid placeholder tokens.
   - Summarise what changed.
   - Commit and push.

6. If no dimensions exist yet, offer to scaffold a starter set:
   - `persona.yaml` — AI role and identity.
   - `tone.yaml` — communication style and formality.
   - `domain.yaml` — subject matter expertise.
   - `constraints.yaml` — behavioral rules and boundaries.
   - `output-format.yaml` — response structure.
