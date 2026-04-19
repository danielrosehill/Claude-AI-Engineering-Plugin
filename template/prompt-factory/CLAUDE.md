# Prompt Factory

This repository is a system prompt factory — a workspace for generating system prompts by defining configurable variable dimensions and combining them into complete prompts. The core idea is combinatorial: define variables along multiple axes (persona, tone, domain, constraints, output format, etc.), then generate prompts by selecting one value from each axis and assembling them into a coherent system prompt.

## Purpose

Maintain a set of variable dimensions, each containing multiple options, and use them to produce a library of generated system prompts. The factory approach enables rapid creation of many prompts from a smaller set of reusable building blocks.

## Workspace Commands

This workspace is provisioned by the `ai-engineering` Claude Code plugin. The plugin's primitives are globally available once installed — they are not duplicated into this repo.

Primary commands:

- `/ai-engineering:configure-variables` — define or edit variable dimensions.
- `/ai-engineering:generate-prompts` — assemble prompts from variables and templates.
- `/ai-engineering:eval-prompt` — evaluate a generated prompt.
- `/ai-engineering:catalog-prompt` — regenerate the browsable catalog.
- `/ai-engineering:version-prompt` — version-bump a prompt.
- `/ai-engineering:search-prompts` — search generated prompts and variables.
- `/ai-engineering:craft-prompt` — draft a one-off prompt directly into `generated/`.

The `prompt-engineer` subagent is available for multi-step tasks.

## Directory Structure

### Variables (`variables/`)

Each variable dimension gets its own YAML file. A dimension is a single axis of variation — for example `persona.yaml` defines persona options, `tone.yaml` defines tone options. The file contains the dimension metadata and a list of named options, each with a text snippet that will be inserted into the final prompt.

### Templates (`templates/`)

Prompt assembly templates that define how variable snippets are combined into a final system prompt. Each template is a markdown file with placeholder tokens (e.g. `{{persona}}`, `{{tone}}`) that get replaced with the selected variable values during generation.

### Generated (`generated/`)

Output directory for generated system prompts. Each generated prompt is a standalone markdown file with frontmatter recording which variables were used to produce it.

### Evals (`evals/`)

Evaluations produced by `/ai-engineering:eval-prompt`. Filed as `<prompt-name>-YYMMDD.md`.

## Variable Dimension File Format

Every variable dimension file in `variables/` must use this structure:

```yaml
dimension: persona
description: "The identity and role the AI assistant should adopt"
required: true

options:
  general-assistant:
    label: "General Assistant"
    snippet: |
      You are a helpful general-purpose AI assistant. You provide clear,
      accurate, and well-reasoned responses across a wide range of topics.

  technical-expert:
    label: "Technical Expert"
    snippet: |
      You are a senior technical expert with deep knowledge across software
      engineering, systems architecture, and development best practices.
      You provide precise, implementation-ready guidance.
```

### Variable Dimension Fields

| Field | Required | Description |
|-------|----------|-------------|
| `dimension` | Yes | Machine-readable name for this variable axis |
| `description` | Yes | Human-readable description of what this dimension controls |
| `required` | Yes | Whether a value must be selected from this dimension for every prompt |
| `options` | Yes | Map of option keys to their label and snippet text |

Each option within `options` must have:

| Field | Required | Description |
|-------|----------|-------------|
| `label` | Yes | Human-readable display name |
| `snippet` | Yes | The text block inserted into the generated prompt when this option is selected |

## Template File Format

Templates in `templates/` define how selected variable snippets are assembled:

```markdown
---
name: "Standard System Prompt"
description: "Default template combining all core dimensions"
dimensions: [persona, tone, domain, constraints, output-format]
---

{{persona}}

{{tone}}

{{domain}}

{{constraints}}

{{output-format}}
```

The `dimensions` list in frontmatter declares which variable dimensions this template expects. Placeholder tokens use the `{{dimension-name}}` syntax and are replaced with the selected option's snippet during generation.

## Generated Prompt File Format

Every generated prompt in `generated/` must use this structure:

```markdown
---
template: standard-system-prompt
generated: YYYY-MM-DD
version: 1
variables:
  persona: technical-expert
  tone: professional
  domain: software-engineering
  constraints: concise
  output-format: structured
---

[Assembled prompt text here]
```

## Suggested Variable Dimensions

Common starter dimensions — add, remove, or rename as needed:

| Dimension | Controls | Example Options |
|-----------|----------|-----------------|
| `persona` | Who the AI is | general-assistant, technical-expert, creative-writer, educator |
| `tone` | Communication style | professional, casual, academic, empathetic, direct |
| `domain` | Subject matter focus | general, software-engineering, data-science, writing, research |
| `constraints` | Behavioral rules | concise, thorough, step-by-step, no-caveats, cite-sources |
| `output-format` | Response structure | freeform, structured, bullet-points, code-first, tutorial |
| `audience` | Who the user is | beginner, intermediate, expert, non-technical, executive |

## Naming Conventions

- **Variable files**: kebab-case matching the dimension name (e.g. `persona.yaml`).
- **Template files**: kebab-case describing the template purpose (e.g. `standard-system-prompt.md`).
- **Generated files**: kebab-case combining key variable selections (e.g. `technical-expert-professional-software.md`).
- **Option keys**: kebab-case within YAML files.

## Writing Guidelines

- Snippets use second person ("You are...") for model-directed instructions, imperative mood for behavioral rules.
- Never use emojis.
- Snippet text must be self-contained and read naturally when inserted into a larger prompt.
- Labels are human-readable title case; option keys are kebab-case.
