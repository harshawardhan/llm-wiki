---
title: Index-First Navigation
type: concept
status: active
created: 2026-04-05
updated: 2026-04-05
source_files:
  - raw/2026-04-05-llm-wiki-concept-note.md
---

# Index-First Navigation

## Summary

Index-first navigation means the agent starts with a maintained catalog file, usually `wiki/index.md`, to discover relevant pages before reading deeper. This treats the wiki itself as the retrieval layer and postpones the need for dedicated search infrastructure.

## Why It Matters

For moderate-scale collections, this approach keeps the system simple, transparent, and easy to inspect. It also nudges the agent to maintain the wiki's navigability as part of normal operation.

## Related Pages

- [[overview]]
- [[concepts/persistent-wiki]]
- [[sources/2026-04-05-llm-wiki-concept-note]]

## Evidence / Sources

- [[sources/2026-04-05-llm-wiki-concept-note]]

## Open Questions

- When does index-first navigation become too slow or incomplete?
- What metadata is worth adding before it becomes clutter?
