---
description: Bump the version of a prompt, record the change, and optionally archive the previous version.
---

Version-bump a prompt when its text has changed meaningfully. Metadata-only edits (tag changes, typo fixes) do not warrant a version bump — only do this when the prompt's semantics have shifted.

## Steps

1. Identify the target prompt:
   - File path, title search, or inline reference as with `/ai-engineering:eval-prompt`.

2. Read its current frontmatter. Capture:
   - Current `version` integer.
   - Current `updated` date.
   - The current prompt body.

3. Confirm the change is substantive. If the diff is trivial (whitespace, typo, tag-only), warn the user and ask whether to skip the version bump.

4. Archive the previous version:
   - **prompt-library workspace**: copy the prompt to `prompts/<category>/_versions/<name>-v<old-version>.md`. Preserve the original frontmatter.
   - **prompt-factory workspace**: copy the assembled prompt to `generated/_versions/<name>-v<old-version>.md`.

5. Update the current file:
   - Increment `version` by 1.
   - Set `updated` to today's date.
   - Leave `created` unchanged.

6. Write a changelog entry inline at the top of the prompt body under an `## Changelog` section (create if absent):
   - `- v<new-version> (YYYY-MM-DD): <one-line description of what changed>`

7. If the user cannot articulate what changed in one line, prompt them — the changelog is the whole point of versioning.

8. Commit with a message like `Bump <prompt-name> to v<new-version>: <description>` and push.

9. Report the new version, the changelog entry, and the path to the archived previous version.
