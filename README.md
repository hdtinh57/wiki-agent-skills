# Wiki Agent Skills

Portable local skills for building and maintaining a persistent markdown knowledge wiki with Codex, Claude Code, and other file-capable agents.

## How to tell your agent to install this

```text
I cloned this repository locally. Please register the markdown skill at `skills/wiki/SKILL.md` as `/wiki`. Use the repository root as the wiki workspace. Source documents will be placed under `raw/`. Keep `/wiki` as the primary user-facing command.
```

This repo is built around one flagship skill:

- **`/wiki`** - the main entrypoint for creating, resuming, ingesting into, querying, and linting a markdown knowledge wiki

## Before first use

Put your source documents into `raw/` before running `/wiki`.

Recommended organization:

```text
raw/
  articles/       # clipped web pages, markdown, html, txt
  papers/         # pdf papers and reports
  transcripts/    # interviews, meetings, videos, podcasts
  assets/         # images or supporting files
```

If you do not want to organize them yet, you can still drop files directly into `raw/` and let the agent sort things out later.

## First-use prompt

After placing your files in `raw/`, tell your agent something like:

```text
/wiki Please use this repository root as the wiki workspace. Check `raw/` for source documents, bootstrap the wiki here if it does not exist yet, then ingest the documents without writing files outside this wiki root.
```

## Ask from the existing wiki

Once the wiki already has content, you can use `/wiki` for question-answering and maintenance too.

Examples:

```text
/wiki What does this wiki currently say about federated learning?
/wiki Answer from the existing wiki first, and only use raw sources if the wiki still has gaps.
/wiki Compare the papers already ingested into this wiki.
/wiki Lint this wiki and tell me what should be merged, renamed, or cleaned up.
```

## What `/wiki` Does

`/wiki` is an all-in-one wiki workflow.

On first run, it should:
- scan the current workspace for an existing wiki
- resume it if found
- otherwise bootstrap a new wiki automatically in this workspace

After that, it should help the agent:
- ingest new sources from `raw/`
- maintain interlinked markdown pages
- answer questions from compiled knowledge
- lint and improve the wiki over time

## Quick Start

1. Clone this repository.
2. Ask your agent to register `skills/wiki/SKILL.md` as `/wiki`.
3. Put your source documents into `raw/`.
4. Run `/wiki` with a first-use prompt like the one above.

## Repository Layout

```text
raw/                    # your source files
  articles/
  papers/
  transcripts/
  assets/
skills/
  wiki/                 # flagship skill
    SKILL.md
    references/
    templates/
    examples/
```

## Design Goals

- portable across Codex, Claude Code, and other file-capable agents
- no vendor-specific runtime or config dependency
- `/wiki` is the only command most users need to remember
- source documents go into `raw/` first
- the wiki root should stay locked during ingest so files do not spill outside it
