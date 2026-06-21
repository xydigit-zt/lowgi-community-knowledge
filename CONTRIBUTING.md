# Contributing Guide

Thank you for considering contributing to the Low-GI Community Knowledge Base!

## Contribution Workflow

1. **Fork** this repository
2. **Create a branch**: `git checkout -b feature/your-feature-name`
3. **Make your changes**
4. **Submit a Pull Request (PR)**

## File Standards (OKF Requirements)

All knowledge files must include YAML frontmatter:

- `type` — **Required**. e.g., `Food`, `Recipe`, `Concept`, `Guide`
- `title` — Recommended
- `description` — Recommended
- `tags` — Recommended (array format)
- `source` — Recommended — cite your information sources
- `timestamp` — Recommended (ISO 8601 format)

### Example

```markdown
---
type: "Food"
title: "Rolled Oats"
description: "Minimally processed rolled oats, a classic low-GI staple."
tags: [grain, breakfast, low-GI, high-fiber]
source: "References from Open Food Facts and Harvard T.H. Chan School of Public Health"
timestamp: 2026-06-21T11:00:00Z
---

# Rolled Oats
```

## Multi-Language Content

- Each language has its own directory: `en/`, `zh/`, etc.
- When adding content, place it in the appropriate language directory
- Keep the directory structure identical across all languages
- Always link to content within the same language (use relative paths like `/en/concepts/`)
- Update the root `index.md` language selection page when adding a new language

## Content Standards

- Cite information sources where possible
- Link to related entries within the knowledge base (use relative paths)
- Keep content objective, science-based, and evidence-supported

## Pull Request Requirements

- Clear title describing the change
- CI checks must pass before merging
- For substantive changes, discussion in the PR is welcome
