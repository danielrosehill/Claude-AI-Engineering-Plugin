# Prompt Factory

A combinatorial prompt-generation workspace. Define variable dimensions, write assembly templates, generate prompts by combining them.

Provisioned by the [`ai-engineering`](https://github.com/danielrosehill/ai-engineering-plugin) Claude Code plugin.

## Structure

```
├── CLAUDE.md          # Workspace instructions
├── variables/         # Variable dimension YAML files
├── templates/         # Prompt assembly templates
├── generated/         # Generated prompts
├── evals/             # Prompt evaluations
└── CATALOG.md         # Generated catalog (run /ai-engineering:catalog-prompt)
```

## Commands

| Command | Purpose |
|---------|---------|
| `/ai-engineering:configure-variables` | Define or edit variable dimensions |
| `/ai-engineering:generate-prompts` | Assemble prompts from variables and templates |
| `/ai-engineering:eval-prompt` | Evaluate a generated prompt |
| `/ai-engineering:catalog-prompt` | Regenerate `CATALOG.md` |
| `/ai-engineering:version-prompt` | Version-bump a prompt |
| `/ai-engineering:search-prompts` | Search the workspace |

## Getting Started

1. Run `/ai-engineering:configure-variables` to define your variable dimensions.
2. Add a template under `templates/` referencing those dimensions.
3. Run `/ai-engineering:generate-prompts` to assemble prompts.
4. Run `/ai-engineering:catalog-prompt` to index everything.
