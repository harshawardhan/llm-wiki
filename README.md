# LLM Wiki

A starter pattern for building personal knowledge bases that are maintained by an LLM.

This repository turns the high-level "LLM-maintained wiki" idea into a concrete, copyable project skeleton. It is intentionally lightweight: markdown-first, easy to open in Obsidian, and designed to work well with agentic coding tools such as Codex or Claude Code.

The original idea document that this repo was built from is preserved in [`REFERENCE_PROMPT.md`](/Users/harsh/Codebase/llm-wiki/REFERENCE_PROMPT.md).

## What this repo gives you

- A clear separation between immutable raw sources and LLM-maintained wiki pages
- An `AGENTS.md` file that defines how the agent should ingest, query, and lint the wiki
- A starter wiki with an index, log, overview page, and category folders
- A structure that works without embeddings or a database at small-to-medium scale

## Directory layout

```text
.
|-- AGENTS.md
|-- README.md
|-- raw/
|   `-- README.md
`-- wiki/
    |-- concepts/
    |   `-- README.md
    |-- entities/
    |   `-- README.md
    |-- index.md
    |-- log.md
    |-- overview.md
    `-- sources/
        `-- README.md
```

## How to use it

1. Open this folder as an Obsidian vault if you want a live wiki/graph interface.
2. Put source material into `raw/`.
3. Open an LLM agent in this repo and tell it to follow [`AGENTS.md`](/Users/harsh/Codebase/llm-wiki/AGENTS.md).
4. Ask it to ingest a source, answer a question using the wiki, or lint the wiki for gaps and inconsistencies.

## Recommended workflow

### Ingest

- Add one source at a time to `raw/`
- Ask the agent to process it
- Review the resulting summary and cross-page updates in `wiki/`

### Query

- Ask questions against the wiki rather than the raw sources
- When a response is worth keeping, ask the agent to file it back into the wiki as a new page

### Lint

- Periodically ask the agent to check for stale claims, missing pages, orphaned notes, or contradictions

## Why start simple

This repo intentionally avoids search infrastructure, databases, or bespoke code. For many personal or research workflows, a well-maintained `index.md` plus disciplined wiki conventions gets surprisingly far. If the wiki outgrows that, you can add tools later.

## Good next steps

- Add a real source file under `raw/` and run your first ingest
- Tweak `AGENTS.md` to match your domain and preferences
- Add frontmatter conventions if you want to use Obsidian Dataview
- Add local search tooling once the wiki becomes large enough to need it
