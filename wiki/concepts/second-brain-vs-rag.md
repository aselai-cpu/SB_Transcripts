---
type: concept
title: Second Brain vs RAG
tags: [second-brain, rag, architecture]
source: "[[2026-06-02-brain-sense-design-discussion]]"
---

# Second Brain vs RAG

How the team framed the core distinction underpinning [[brain-sense]].

## Second brain (LLM wiki)
- Three operations: **ingest, query, lint**.
- **Ingest synthesizes**: the LLM reads raw material and writes *summarized* or
  *ontology-extracted* wiki pages — synthesized data, not raw chunks. This is
  knowledge *creation*, and it's **opinionated** (driven by the prompt/ontology).
- **Query** then behaves like RAG over the synthesized wiki pages.
- Net: the **LLM runs twice** — at ingest (synthesis) and at query (generation):
  a "dual pass." Dynamic and self-updating; gets richer over time.
- Trade-off: because ingest also generates, a second brain **can hallucinate
  more** than a plain RAG.

## RAG
- Retrieve → augment → generate. LLM appears **only at query time**.
- Stores/retrieves the **raw** data (chunks + embeddings; hybrid = dense +
  sparse). Optional ingest step only for entity extraction in graph RAG.
- Static: works with existing, confirmed data; no knowledge creation.

## Relationship
[[annabel-tukiman]]'s framing: **RAG is a subset of the second brain** — the
second brain wraps RAG-style query with a synthesis-at-ingest step. Both are
knowledge-management systems; the second brain originated as a *personal* KMS
(see "Building a Second Brain", Tiago Forte, 2022 — pre-LLM).

## Related → [[ingestion-archetypes-ontologies]], [[team-brain-merging]], [[brain-sense]]
