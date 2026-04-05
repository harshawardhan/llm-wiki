# Log

Append-only chronological record of major wiki operations.

## [2026-04-05] seed | repository scaffold

Seeded the initial LLM wiki starter structure.

Pages created:

- [[overview]]
- [[concepts/README]]
- [[entities/README]]
- [[sources/README]]

Infrastructure created:

- `AGENTS.md`
- `raw/README.md`
- `wiki/index.md`

Follow-up:

- Add the first real source under `raw/`
- Ingest it into `wiki/sources/`
- Expand concept and entity pages from actual material

## [2026-04-05] ingest | LLM Wiki Concept Note

Ingested the first example source into the wiki to demonstrate the full maintenance loop.

Pages created:

- [[sources/2026-04-05-llm-wiki-concept-note]]
- [[concepts/persistent-wiki]]
- [[concepts/ingest-query-lint-loop]]
- [[concepts/index-first-navigation]]
- [[entities/Obsidian]]
- [[entities/NotebookLM]]
- [[entities/Vannevar Bush]]

Pages updated:

- [[index]]
- [[overview]]

Notes:

- This ingest is intentionally self-referential so the repository demonstrates its own pattern.
- Future ingests should come from real external source material placed in `raw/`.
