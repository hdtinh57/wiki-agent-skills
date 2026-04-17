---
name: wiki
description: Build, resume, and maintain a persistent markdown knowledge wiki. Auto-detect an existing wiki, bootstrap a new one on first run, ingest new sources, answer from compiled notes, and lint for consistency.
version: 1.0.0
license: MIT
---

# Wiki

`/wiki` is the flagship skill in this repository.

It helps an agent maintain a persistent, interlinked markdown knowledge base instead of re-deriving knowledge from raw sources on every question. The wiki is the long-lived artifact; the agent keeps it current.

This skill is designed to be portable across Codex, Claude Code, and other file-capable coding agents. It does **not** depend on any vendor-specific runtime or config system.

## What `/wiki` Should Do

Use this skill when the user wants to:
- start a new personal or research wiki
- continue working in an existing wiki
- ingest a new source into the wiki
- ask questions against the compiled wiki
- lint, audit, or clean up wiki structure and consistency

`/wiki` is an all-in-one entrypoint. The user should not need to remember separate commands for init, ingest, query, or lint.

## Expected user workflow

1. Put source documents into `raw/`
2. Invoke `/wiki`
3. Let the agent choose or bootstrap a single `WIKI_ROOT`
4. Ingest from `raw/` and write all generated artifacts only inside `WIKI_ROOT`

If the user has not organized the sources yet, files may still be placed directly in `raw/`.

## Source document placement

Recommended source layout:

```text
raw/
  articles/
  papers/
  transcripts/
  assets/
```

Use these folders as guidance:
- `raw/articles/` for saved articles, markdown, html, or txt
- `raw/papers/` for PDF papers and reports
- `raw/transcripts/` for transcripts and long-form notes
- `raw/assets/` for images or supporting files

If files are placed directly under `raw/`, the agent may still ingest them, but it should not create wiki outputs next to those files unless that location is inside the chosen wiki structure.

## Core Model

The wiki has three layers:

1. **Raw sources**: immutable source material the agent reads from but does not rewrite
2. **Wiki pages**: markdown pages the agent creates and maintains
3. **Schema**: a markdown contract that defines structure, conventions, and thresholds

Typical layout:

```text
wiki/
  SCHEMA.md
  index.md
  log.md
  raw/
    articles/
    papers/
    transcripts/
    assets/
  entities/
  concepts/
  comparisons/
  queries/
```

## First-Run Behavior: Auto-Detect or Bootstrap

When `/wiki` is invoked, do this before anything else.

### Step 1: Scan for an existing wiki

Inspect the current working directory and nearby folders for a probable wiki. A strong candidate usually contains at least:
- `SCHEMA.md`
- `index.md`
- `log.md`
- one or more of `raw/`, `entities/`, `concepts/`, `comparisons/`, `queries/`

### Step 2: Decide what to do

- **If exactly one clear wiki exists**: resume it
- **If no wiki exists**: bootstrap a new one in the most sensible location
- **If multiple plausible wikis exist**: pick the strongest candidate only if the choice is obvious; otherwise ask the user to disambiguate before writing anything

### Step 3: Lock the wiki root before modifying

Before creating, updating, or moving any file, the agent must choose a single wiki root and treat it as `WIKI_ROOT` for the rest of the workflow.

- All generated artifacts must live inside `WIKI_ROOT`
- Do not create wiki files in the workspace root, parent directories, sibling directories, or arbitrary folders outside `WIKI_ROOT`
- If the source files live outside `WIKI_ROOT`, they may be read from there, but all wiki outputs still belong under `WIKI_ROOT`
- If root selection is ambiguous, resolve that ambiguity first instead of writing files optimistically

### Step 4: Resume before modifying

For an existing wiki, always orient first:
1. Read `SCHEMA.md`
2. Read `index.md`
3. Read the most recent entries in `log.md`
4. Search for relevant pages before creating anything new

Never create duplicate pages when an existing page already covers the topic.

### Step 5: Prefer in-place resume over broad workspace inference

If the current working directory is already clearly the wiki root, keep working there.
Do not expand the write scope to the parent folder or the rest of the workspace unless the user explicitly asks for that.

## Wiki Root Lock

Once `WIKI_ROOT` is chosen, every output path must be a descendant of that root.

This includes:
- `SCHEMA.md`
- `index.md`
- `log.md`
- any entity, concept, comparison, or query page
- any generated summary or synthesis file
- any organizational file created during ingest or linting

Before writing any file, the agent should effectively check:
- is this path inside `WIKI_ROOT`?
- does this file belong to one of the wiki's approved subdirectories or top-level wiki files?

If the answer is no, do not write the file.

## Bootstrapping a New Wiki

If no wiki exists, create one automatically.

### Default structure

Create:
- `SCHEMA.md`
- `index.md`
- `log.md`
- `raw/articles/`
- `raw/papers/`
- `raw/transcripts/`
- `raw/assets/`
- `entities/`
- `concepts/`
- `comparisons/`
- `queries/`

### Default behavior

- Prefer the current working directory when it is clearly intended to hold the wiki
- Otherwise create a dedicated `wiki/` directory under the current workspace
- Use the templates in `templates/` as the starting point
- Tailor `SCHEMA.md` to the domain the user is building
- Do not create bootstrap files outside the chosen `WIKI_ROOT`

## Operating Rules

### 1. Raw sources are immutable

The agent may add new raw sources, but should not rewrite the content of already-captured sources except for obvious filename corrections.

### 2. Wiki pages are agent-maintained

The agent should:
- create pages when a concept or entity is important enough
- update existing pages when new evidence arrives
- add cross-links
- keep summaries current
- record contradictions instead of silently flattening them

### 3. Every structural change updates navigation

Whenever the agent creates or meaningfully changes a page, it should also:
- update `index.md`
- append an entry to `log.md`
- bump the page's `updated` date if frontmatter is used

### 4. Avoid duplicate pages

Before creating a new page, search the wiki for:
- the same entity under a different file name
- topic pages that already cover the concept
- query pages that should become a concept or comparison page instead

### 5. Keep writes inside the wiki structure

New or updated content should go only into the wiki's approved structure under `WIKI_ROOT`, such as:
- `raw/`
- `entities/`
- `concepts/`
- `comparisons/`
- `queries/`
- `SCHEMA.md`
- `index.md`
- `log.md`

Do not spill pages, notes, summaries, or scratch artifacts into unrelated folders.

## Standard Workflows

### Ingest

When the user provides a source or asks to add one:
1. capture or confirm the source in `raw/`
2. extract the key claims, entities, concepts, and relationships
3. update existing pages where possible
4. create new pages only when the topic is central or recurring
5. update `index.md`
6. append an ingest entry to `log.md`

### Ingest output placement

During ingest, keep outputs disciplined:
- if the source is already in `WIKI_ROOT/raw/`, do not treat nearby non-wiki folders as output targets
- if the source is outside the wiki, copy or reference it into `WIKI_ROOT/raw/` before integrating it
- place durable notes only in `entities/`, `concepts/`, `comparisons/`, or `queries/`
- keep `index.md` and `log.md` at the top level of `WIKI_ROOT`
- do not create sibling markdown files next to the source PDF unless that location is inside `WIKI_ROOT`

### Query

When the user asks a question:
1. read `index.md` first
2. identify relevant existing pages
3. answer from the compiled wiki when possible
4. if the answer produces durable value, optionally file it under `queries/`
5. if the question reveals a gap, create or improve the relevant wiki pages

### Lint / Audit

When the user asks to lint or health-check the wiki, look for:
- orphan pages with few or no inbound references
- duplicate or overlapping pages
- stale summaries
- missing `index.md` entries
- missing log entries
- tag drift or naming drift
- contradictions that should be surfaced more explicitly
- files written outside `WIKI_ROOT` that appear to be accidental wiki artifacts

## Page Guidelines

### File naming
- lowercase
- hyphen-separated
- no spaces

### Suggested frontmatter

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

Frontmatter is recommended, but if the existing wiki does not use it, follow the local convention instead of forcing a migration.

### When to create a page
Create a page when:
- the entity or concept is central to a source, or
- it appears repeatedly across sources, or
- it is likely to matter again later

Do **not** create pages for every passing mention.

## Templates and References

Use the files in this skill directory when initializing a new wiki:
- `templates/SCHEMA.template.md`
- `templates/index.template.md`
- `templates/log.template.md`

Reference background:
- `references/llm-wiki-pattern.md`

## Output Expectations

When working with `/wiki`, the agent should report:
- which wiki path it chose or resumed
- whether it resumed or bootstrapped
- what pages or files it created/updated
- any ambiguity, contradiction, or follow-up risk the user should know about
