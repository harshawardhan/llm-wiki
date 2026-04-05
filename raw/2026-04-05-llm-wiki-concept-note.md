# LLM Wiki Concept Note

Date: 2026-04-05
Type: idea note

## Summary

This source proposes a pattern for personal knowledge management in which an LLM incrementally maintains a markdown wiki rather than relying only on retrieval over raw documents at query time.

The central idea is that the knowledge base should be a persistent, compounding artifact. When new material arrives, the agent should integrate it into the existing wiki by updating summaries, concepts, entity pages, and cross-references instead of rediscovering everything from scratch for each question.

The architecture has three layers:

- Raw sources: immutable source material
- The wiki: LLM-authored markdown pages
- The schema: instructions that define structure and workflows for the agent

The source also defines three recurring operations:

- Ingest: read a source and update the wiki
- Query: answer questions from the maintained wiki and optionally file valuable outputs back into it
- Lint: check the wiki for contradictions, stale claims, orphan pages, and missing structure

The note argues that this works because LLMs are well-suited to the maintenance burden that makes human-maintained wikis decay over time.

## Key Ideas

- Persistent synthesis is more valuable than repeated one-off retrieval
- Cross-links and page updates should accumulate over time
- `index.md` and `log.md` can provide lightweight navigation without requiring RAG infrastructure
- Obsidian is a natural interface for browsing and inspecting the wiki
- Small CLI tools or local search can be added later if scale demands it

## Named Entities Mentioned

- Obsidian
- NotebookLM
- ChatGPT
- qmd
- Vannevar Bush
- Memex

## Open Questions

- At what scale does index-first navigation stop being sufficient?
- Which page types are most useful across domains?
- How much frontmatter is helpful before schema overhead starts to dominate?
