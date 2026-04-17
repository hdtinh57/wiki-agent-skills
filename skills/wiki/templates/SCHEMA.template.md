# Wiki Schema

> Fill this file in or let the agent adapt it to the domain.
> This file is the operating contract for the wiki.

## Domain

Describe what this wiki covers in one short paragraph.

## Goals

- What kinds of questions should this wiki answer well?
- What kinds of source material belong here?
- What should stay out of scope?

## Structure Rules

- File names use lowercase kebab-case
- `index.md` is the content catalog
- `log.md` is append-only chronological history
- Raw sources live under `raw/`
- Durable knowledge lives in `entities/`, `concepts/`, `comparisons/`, and `queries/`

## Page Thresholds

Create a dedicated page when:
- a concept/entity is central to a source, or
- it appears repeatedly across sources, or
- it is likely to matter again later

Do not create pages for passing mentions.

## Recommended Frontmatter

```yaml
---
title: Page Title
created: YYYY-MM-DD
updated: YYYY-MM-DD
type: entity | concept | comparison | query | summary
tags: []
sources: []
---
```

## Tag Taxonomy

List the approved top-level tags for this wiki here.
Add new tags here before using them broadly.

## Update Policy

When new information conflicts with existing content:
1. Prefer newer and better-supported evidence
2. Keep both positions when the conflict is still unresolved
3. Note the contradiction explicitly instead of silently overwriting it
4. Surface important contradictions in lint/audit output
