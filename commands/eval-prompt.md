---
description: Evaluate a prompt against quality heuristics and optional sample inputs, and record the evaluation in the workspace.
---

Evaluate an existing prompt for clarity, structure, and likely effectiveness. Record the evaluation so it lives alongside the prompt.

## Steps

1. Identify the target prompt. Accept any of:
   - A file path to an existing prompt in the workspace.
   - A prompt name or title (search `prompts/` and `generated/` for matches).
   - Inline prompt text pasted by the user.

2. Run the heuristic review and report findings under these headings:
   - **Role / Task clarity** — is the job unambiguous?
   - **Constraint coverage** — are length, format, tone, and forbidden outputs specified?
   - **Input contract** — are input placeholders clearly delimited and typed?
   - **Output contract** — is the expected output shape explicit enough to validate programmatically?
   - **Failure modes** — what does the prompt say (or fail to say) about edge cases, refusals, or ambiguous input?
   - **Style issues** — vague qualifiers, hedging, emoji, repetition, contradictory instructions.
   - **Model fit** — is the prompt written in a way that matches the declared target model's strengths?

3. Score each heading 1–5 and give an overall score out of 35. Include a one-line rationale per score.

4. If the user supplied or approves sample inputs, synthesize expected outputs for 2–3 representative cases. Flag inputs where the prompt's behavior is underspecified.

5. Suggest concrete rewrites. Show a diff-style before/after for the top 1–3 changes, not a full rewrite.

6. Record the evaluation:
   - **prompt-library workspace**: append an `## Evaluation (YYYY-MM-DD)` section to the prompt file, or write a sibling file at `prompts/<category>/<name>.eval.md` if the inline version would bloat the prompt.
   - **prompt-factory workspace**: write to `evals/<prompt-name>-YYMMDD.md`.
   - **Inline-only prompt**: return the evaluation in chat without filing it, and offer to save it.

7. If the evaluation produced substantive rewrites the user accepted, bump the prompt's `version` and update its `updated` date via `/ai-engineering:version-prompt`.

8. Commit and push the evaluation.
