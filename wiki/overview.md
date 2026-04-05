# Overview

This wiki is a persistent knowledge base maintained by an LLM.

## Purpose

The goal is to accumulate understanding over time instead of rediscovering it from raw documents on every query. New sources should be integrated into the existing synthesis, not merely indexed for retrieval.

## Structure

- `raw/` holds immutable source material.
- `wiki/sources/` holds source summary pages.
- `wiki/concepts/` holds synthesized topic pages.
- `wiki/entities/` holds entity pages for important people, organizations, tools, places, or other recurring objects.
- [`log.md`](/Users/harsh/Codebase/llm-wiki/wiki/log.md) tracks major operations over time.
- [`index.md`](/Users/harsh/Codebase/llm-wiki/wiki/index.md) provides content-oriented navigation.

## Current State

This wiki now includes a first example ingest based on the repository's own concept note. The current pages define the core pattern, the operating loop, and a few reference entities that help explain how the system differs from retrieval-only workflows.

## Next Useful Actions

- Add a real external source to `raw/`
- Create a second source summary under `wiki/sources/`
- Revise existing concept pages with evidence from outside the seed note
- Add new concepts or entities only when repeated material justifies them
