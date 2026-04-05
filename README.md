# LLM Wiki

A markdown-first starter repo for building personal knowledge bases that are maintained by an LLM.

Instead of asking the model to rediscover answers from raw documents every time, this pattern has the model incrementally maintain a persistent wiki: summaries, concept pages, entity pages, indexes, and logs that compound over time.

The original idea document is preserved in [`REFERENCE_PROMPT.md`](/Users/harsh/Codebase/llm-wiki/REFERENCE_PROMPT.md).

## What This Is

This repo gives you a minimal but usable structure for an LLM-maintained wiki:

- `raw/` for immutable source material
- `wiki/` for LLM-authored markdown pages
- `AGENTS.md` for the maintenance rules the agent should follow
- `index.md` and `log.md` for lightweight navigation and chronology

It is designed to work well with Obsidian plus an agentic coding tool like Codex or Claude Code.

## Why This Pattern

Most file-chat and RAG workflows reconstruct knowledge from scratch on each query. That works, but the synthesis is transient.

This pattern is different:

- new sources update existing pages instead of just being embedded for later retrieval
- cross-links and contradictions accumulate over time
- reusable answers can be filed back into the wiki as durable pages
- the wiki becomes the main knowledge artifact, not chat history

## Quick Start

1. Clone this repo or copy the folder.
2. Open it as an Obsidian vault if you want live graph/navigation.
3. Put a source document into `raw/`.
4. Open an LLM agent in this repo and tell it to follow [`AGENTS.md`](/Users/harsh/Codebase/llm-wiki/AGENTS.md).
5. Ask the agent to ingest the source and update the wiki.

## Repo Layout

```text
.
|-- AGENTS.md
|-- REFERENCE_PROMPT.md
|-- README.md
|-- raw/
|   |-- README.md
|   `-- 2026-04-05-llm-wiki-concept-note.md
`-- wiki/
    |-- concepts/
    |   |-- README.md
    |   |-- index-first-navigation.md
    |   |-- ingest-query-lint-loop.md
    |   `-- persistent-wiki.md
    |-- entities/
    |   |-- README.md
    |   |-- NotebookLM.md
    |   |-- Obsidian.md
    |   `-- Vannevar Bush.md
    |-- sources/
    |   |-- README.md
    |   `-- 2026-04-05-llm-wiki-concept-note.md
    |-- index.md
    |-- log.md
    `-- overview.md
```

## Included Example

The repo already includes one example ingest so the workflow is concrete rather than purely theoretical:

- raw source: [`raw/2026-04-05-llm-wiki-concept-note.md`](/Users/harsh/Codebase/llm-wiki/raw/2026-04-05-llm-wiki-concept-note.md)
- source summary: [`wiki/sources/2026-04-05-llm-wiki-concept-note.md`](/Users/harsh/Codebase/llm-wiki/wiki/sources/2026-04-05-llm-wiki-concept-note.md)
- derived concept pages in [`wiki/concepts/`](/Users/harsh/Codebase/llm-wiki/wiki/concepts/README.md)
- derived entity pages in [`wiki/entities/`](/Users/harsh/Codebase/llm-wiki/wiki/entities/README.md)

That example is intentionally self-referential: it ingests the LLM Wiki idea into the LLM Wiki itself.

## Typical Workflow

### Ingest

- Add a new source to `raw/`
- Ask the agent to read it and update relevant wiki pages
- Review the created or updated pages in `wiki/`

### Query

- Ask questions against the wiki, not just the raw source files
- Keep durable outputs by filing them back into the wiki

### Lint

- Periodically ask the agent to check for contradictions, stale claims, orphan pages, weak summaries, and missing links

## Why Start Simple

This repo deliberately avoids databases, embeddings, and custom infrastructure. For many personal and research workflows, a disciplined markdown structure plus a maintained `index.md` is enough to get real value quickly.

If the wiki grows large, you can add:

- frontmatter conventions for Dataview
- local markdown search tooling
- custom ingest helpers
- charts, slide decks, or other generated outputs

## Files To Read First

- [`README.md`](/Users/harsh/Codebase/llm-wiki/README.md): project overview
- [`AGENTS.md`](/Users/harsh/Codebase/llm-wiki/AGENTS.md): how the agent should operate
- [`wiki/index.md`](/Users/harsh/Codebase/llm-wiki/wiki/index.md): content navigation
- [`wiki/log.md`](/Users/harsh/Codebase/llm-wiki/wiki/log.md): chronological history

## Good Next Steps

- Add a real external source under `raw/`
- Run a second ingest and update the existing concept pages
- Tune [`AGENTS.md`](/Users/harsh/Codebase/llm-wiki/AGENTS.md) for your domain
- Add frontmatter or search tooling only when the wiki actually needs it
