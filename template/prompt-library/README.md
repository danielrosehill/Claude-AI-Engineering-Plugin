# Prompt Library

A curated library of prompts for large language models, organised by category with rich metadata.

Provisioned by the [`ai-engineering`](https://github.com/danielrosehill/ai-engineering-plugin) Claude Code plugin.

## Structure

```
├── CLAUDE.md          # Workspace instructions
├── prompts/           # All prompts, organised by category subfolder
├── categories/        # Category definition files
└── CATALOG.md         # Generated catalog (run /ai-engineering:catalog-prompt)
```

## Commands

The plugin provides all working commands globally:

| Command | Purpose |
|---------|---------|
| `/ai-engineering:craft-prompt` | Draft a new prompt with metadata |
| `/ai-engineering:search-prompts` | Search the library |
| `/ai-engineering:eval-prompt` | Evaluate an existing prompt |
| `/ai-engineering:catalog-prompt` | Regenerate `CATALOG.md` |
| `/ai-engineering:version-prompt` | Version-bump a prompt |

## Getting Started

1. Run `/ai-engineering:craft-prompt` to add your first prompt.
2. Run `/ai-engineering:catalog-prompt` to generate an index.
3. Commit and push as you go.
