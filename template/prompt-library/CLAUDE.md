# Prompt Library

This repository is a curated prompt library — a structured collection of prompts for use with large language models, organised by category with rich metadata for discovery and reuse.

## Purpose

Maintain a well-organised, searchable library of prompts that can be browsed, searched, and reused. Each prompt is stored as a standalone markdown file with frontmatter metadata enabling filtering by category, tags, model compatibility, and use case.

## Workspace Commands

This workspace is provisioned by the `ai-engineering` Claude Code plugin. The plugin's primitives are globally available once installed — they are not duplicated into this repo.

Primary commands:

- `/ai-engineering:craft-prompt` — draft a new prompt with full metadata.
- `/ai-engineering:search-prompts` — search across the library.
- `/ai-engineering:eval-prompt` — evaluate an existing prompt against quality heuristics.
- `/ai-engineering:catalog-prompt` — regenerate the browsable catalog.
- `/ai-engineering:version-prompt` — version-bump a prompt and archive the prior version.

The `prompt-engineer` subagent is available for multi-step tasks.

## Directory Structure

### Prompts (`prompts/`)

All prompts live here, organised into category subfolders. Each prompt is a single markdown file following the standard format defined below. Create subfolders by category as needed (e.g. `prompts/writing/`, `prompts/coding/`, `prompts/research/`).

### Categories (`categories/`)

Category definition files. Each category gets a markdown file describing the category, its intended scope, and guidelines for what belongs in it. These serve both as an index and as documentation for contributors.

### Versioned archives (`prompts/<category>/_versions/`)

Previous versions of prompts are archived here by `/ai-engineering:version-prompt`. Do not edit the archives — they are a historical record.

## Prompt File Format

Every prompt file must use this structure:

```markdown
---
title: "Descriptive Prompt Title"
category: coding
tags: [python, debugging, code-review]
models: [general]
difficulty: intermediate
version: 1
created: YYYY-MM-DD
updated: YYYY-MM-DD
---

# Descriptive Prompt Title

## Description

A one-to-three sentence summary of what this prompt does, when to use it, and what kind of output to expect.

## Prompt

\`\`\`text
The actual prompt text goes here. This is what gets copied and sent to the model.
\`\`\`

## Usage Notes

Any guidance on how to use the prompt effectively — recommended models, parameter suggestions, input formatting, expected output shape, or known limitations.

## Variations

Optional section listing alternative phrasings, parameter swaps, or adapted versions for different contexts.

## Example Output

Optional section showing a representative sample of what the prompt produces.

## Changelog

- v1 (YYYY-MM-DD): initial version.
```

### Frontmatter Fields

| Field | Required | Description |
|-------|----------|-------------|
| `title` | Yes | Human-readable prompt name |
| `category` | Yes | Primary category (must match a subfolder in `prompts/`) |
| `tags` | Yes | List of descriptive tags for search and filtering |
| `models` | No | Target models or `[general]` if model-agnostic |
| `difficulty` | No | `basic`, `intermediate`, or `advanced` |
| `version` | Yes | Integer version number, increment on significant edits |
| `created` | Yes | Date the prompt was first added |
| `updated` | Yes | Date of the last edit |

## Writing Guidelines

- Write prompts that are self-contained — a reader should not need external context to use one.
- Use clear, direct language in the prompt text itself.
- Never use emojis.
- Include enough metadata that the prompt is discoverable through search.
- Prefer specific, well-scoped prompts over sprawling multi-purpose ones.
- Tags should be lowercase, hyphenated, and descriptive (e.g. `chain-of-thought`, `few-shot`, `data-analysis`).

## Naming Conventions

- **Prompt files**: kebab-case matching the prompt's purpose (e.g. `debug-python-traceback.md`, `summarize-research-paper.md`).
- **Category folders**: short lowercase names (e.g. `coding/`, `writing/`, `research/`, `analysis/`).
- **Category definition files**: match the folder name (e.g. `categories/coding.md`).

## Organisation Rules

1. **One prompt per file** — do not combine unrelated prompts.
2. **Every prompt has frontmatter** — no exceptions.
3. **Category folders mirror category definitions** — if a category folder exists in `prompts/`, a matching definition should exist in `categories/`.
4. **Tags are consistent** — reuse existing tags before inventing new ones; check existing prompts for established vocabulary.
5. **Version on significant changes** — bump the version number when the prompt text changes meaningfully, not for metadata-only edits. Use `/ai-engineering:version-prompt`.
