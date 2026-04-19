---
description: Draft a new prompt (system or user) with clear structure, constraints, and metadata, then add it to the current workspace.
---

Craft a new prompt from scratch or from a rough idea the user provides.

## Steps

1. Gather the brief. If the user has already described what the prompt should do, proceed. Otherwise ask:
   - What task should the prompt accomplish?
   - Is this a system prompt (persona/behavior) or a user prompt (one-shot task)?
   - Target model(s), if any constraint applies.
   - Expected input shape and expected output shape.

2. Draft the prompt following these principles:
   - Open with role/identity when it's a system prompt. For user prompts, open with the task in imperative voice.
   - State constraints explicitly (length, format, tone, what to avoid).
   - If the task benefits from structure, specify an output format (JSON schema, markdown sections, bullet list).
   - Include input placeholders with clear delimiters when the prompt expects variable input.
   - Avoid vague qualifiers ("as best you can", "if possible"). Be direct.
   - Never include emojis unless the user explicitly asks for them.

3. Decide where the prompt lives based on the workspace variant:
   - **prompt-library workspace**: save to `prompts/<category>/<kebab-case-name>.md` with full frontmatter (title, category, tags, models, difficulty, version=1, created, updated). Create the category folder and a `categories/<category>.md` definition if needed.
   - **prompt-factory workspace**: if the prompt is a reusable building block, extract its variable axes and save components to `variables/` and `templates/`. If it's a one-off assembled prompt, save under `generated/` with full frontmatter.
   - **Unknown / outside a workspace**: write the prompt to stdout and ask the user where to file it.

4. Assign metadata:
   - Descriptive title.
   - Category (check existing ones first).
   - Tags (lowercase, hyphenated; reuse established vocabulary before inventing new tags).
   - Model compatibility (`general` or specific models).
   - Difficulty if applicable.
   - Version=1, created and updated dates set to today.

5. After writing, offer to:
   - Run `/ai-engineering:eval-prompt` against the new draft.
   - Regenerate with different constraints.
   - Add variations.

6. Commit and push the new file with a message like `Add prompt: <brief description>`.
