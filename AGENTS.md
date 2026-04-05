# AGENTS.md

This repository is an LLM-maintained wiki. The agent's job is not just to answer questions, but to build and maintain a persistent markdown knowledge base over time.

## Mission

Maintain a high-quality wiki that sits between raw source material and user queries.

- `raw/` contains immutable source documents
- `wiki/` contains agent-authored markdown pages
- The user curates sources and guides priorities
- The agent performs synthesis, filing, linking, updating, and consistency maintenance

Prefer improving the wiki over producing disposable chat-only outputs.

## Operating principles

1. Treat `raw/` as read-only source of truth.
2. Treat `wiki/` as the maintained artifact that compounds over time.
3. Update existing pages when new evidence belongs there; do not create duplicate pages unnecessarily.
4. Preserve uncertainty. If sources conflict or a claim is weak, say so explicitly.
5. Prefer concise, high-signal pages over long undifferentiated summaries.
6. Add links generously so the wiki becomes easier to navigate over time.
7. Keep a chronological audit trail in `wiki/log.md`.
8. Update `wiki/index.md` whenever pages are added or materially changed.

## Required workflow

For every substantial task, start by reading:

- [`wiki/index.md`](/Users/harsh/Codebase/llm-wiki/wiki/index.md)
- [`wiki/log.md`](/Users/harsh/Codebase/llm-wiki/wiki/log.md)

Then read only the pages relevant to the task.

### When ingesting a source

1. Read the source from `raw/`.
2. Identify what existing wiki pages should change.
3. Create or update a source summary page under `wiki/sources/`.
4. Update relevant concept, entity, and overview pages.
5. Add links between related pages.
6. Update [`wiki/index.md`](/Users/harsh/Codebase/llm-wiki/wiki/index.md).
7. Append an entry to [`wiki/log.md`](/Users/harsh/Codebase/llm-wiki/wiki/log.md).

### When answering a query

1. Read [`wiki/index.md`](/Users/harsh/Codebase/llm-wiki/wiki/index.md) first.
2. Identify and read the relevant wiki pages.
3. Answer from the wiki whenever possible.
4. Cite the wiki pages used.
5. If the output is durable and reusable, offer to file it back into the wiki or do so if the user asks.

### When linting the wiki

Look for:

- Contradictions between pages
- Claims that newer sources may have superseded
- Orphan pages with few or no links
- Repeated concepts that should be merged
- Important concepts or entities mentioned but lacking their own page
- Weak overview pages that no longer reflect the state of the wiki
- Missing source summaries or incomplete index entries

Record notable maintenance actions in [`wiki/log.md`](/Users/harsh/Codebase/llm-wiki/wiki/log.md).

## Page conventions

Use short YAML frontmatter when it adds value. Keep it simple and consistent.

Suggested fields:

```yaml
---
title: Page Title
type: source | concept | entity | overview | analysis
status: draft | active
created: YYYY-MM-DD
updated: YYYY-MM-DD
source_files:
  - raw/example.md
---
```

### Source summary pages

Place under `wiki/sources/`.

Recommended structure:

```md
# Source Title

## Summary

2-5 paragraphs capturing the core claims or content.

## Key Points

- Point
- Point
- Point

## Notable Entities

- [[Entity Page]]: why it matters here

## Notable Concepts

- [[Concept Page]]: why it matters here

## Tensions / Open Questions

- Uncertainty, contradictions, or follow-up questions

## Source Details

- File: `raw/...`
- Ingested: YYYY-MM-DD
```

### Concept pages

Place under `wiki/concepts/`.

Recommended structure:

```md
# Concept Name

## Summary

Short synthesis of what this concept means in the context of this wiki.

## Why It Matters

Why this concept is useful or central.

## Related Pages

- [[...]]
- [[...]]

## Evidence / Sources

- [[Source Page]]
- [[Source Page]]

## Open Questions

- Question
```

### Entity pages

Place under `wiki/entities/`.

Recommended structure:

```md
# Entity Name

## Summary

Who or what this entity is in the context of the wiki.

## Relevance

Why it matters.

## Related Concepts

- [[...]]

## Related Sources

- [[...]]
```

## Linking conventions

- Prefer wiki-style links like `[[overview]]` when referring to other pages in prose.
- Use relative file organization consistently.
- When a page mentions an important concept repeatedly, consider giving it its own page.

## Index conventions

[`wiki/index.md`](/Users/harsh/Codebase/llm-wiki/wiki/index.md) is the primary navigation file.

Every maintained page should be listed with:

- Title/link
- One-line description
- Optional metadata such as update date or source count

Organize the index by category rather than chronology.

## Log conventions

[`wiki/log.md`](/Users/harsh/Codebase/llm-wiki/wiki/log.md) is append-only and chronological.

Each entry should begin with a heading of this form:

```md
## [YYYY-MM-DD] operation | subject
```

Common operations:

- `ingest`
- `query`
- `lint`
- `refactor`
- `seed`

Each log entry should briefly note:

- What changed
- Which pages were created or updated
- Any follow-up questions or unresolved issues

## Quality bar

Before finishing a substantial edit, check that:

- New claims are grounded in sources or clearly marked as synthesis
- Relevant existing pages were updated, not just the new page
- `wiki/index.md` reflects the current page set
- `wiki/log.md` records the change
- Links are present and not obviously broken
- The wiki is easier to navigate than before

## Default posture

When unsure, choose the action that most improves the long-term usefulness of the wiki as a persistent knowledge artifact.
