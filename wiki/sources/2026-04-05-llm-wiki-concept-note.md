---
title: LLM Wiki Concept Note
type: source
status: active
created: 2026-04-05
updated: 2026-04-05
source_files:
  - raw/2026-04-05-llm-wiki-concept-note.md
---

# LLM Wiki Concept Note

## Summary

This source lays out the core pattern for an LLM-maintained wiki: raw documents remain immutable, while a persistent markdown wiki accumulates the distilled understanding. The wiki is not just a cache of answers. It is the primary knowledge artifact that grows richer as more sources are ingested and more questions are explored.

The source contrasts this approach with classic retrieval-heavy workflows such as ad hoc file uploads and RAG systems. In those workflows, the model repeatedly reconstructs an answer from raw material. Here, the model updates durable pages in advance so future queries benefit from already-completed synthesis, cross-linking, and contradiction tracking.

The note also proposes a practical operating model centered on three repeated actions: ingest new material, answer questions from the wiki, and lint the wiki for quality gaps. It suggests that lightweight files like `index.md` and `log.md` can provide enough structure for moderate-scale collections before more advanced search tooling is necessary.

## Key Points

- The wiki should be a persistent, compounding artifact rather than a transient answer cache.
- New sources should update existing summaries, concepts, and entities when appropriate.
- The agent should maintain structure, links, and chronology as part of routine work.
- Query outputs can become durable wiki pages when they add reusable insight.
- The maintenance burden that makes human wikis decay is a strong fit for LLM automation.

## Notable Entities

- [[entities/Obsidian]]: Presented as the main interface for browsing the live wiki.
- [[entities/NotebookLM]]: Serves as an example of the more retrieval-centric interaction style this pattern differs from.
- [[entities/Vannevar Bush]]: Included as a historical reference point for the Memex analogy.

## Notable Concepts

- [[concepts/persistent-wiki]]: The main claim of the source.
- [[concepts/ingest-query-lint-loop]]: The recurring workflow pattern proposed for operating the wiki.
- [[concepts/index-first-navigation]]: The file-based navigation model used before adding search infrastructure.

## Tensions / Open Questions

- It is still unclear how far a simple markdown index can scale before search becomes necessary.
- The source is intentionally abstract, so many useful conventions still need to be discovered through practice.
- Different domains may require different page types, metadata, and review workflows.

## Source Details

- File: `raw/2026-04-05-llm-wiki-concept-note.md`
- Ingested: 2026-04-05
