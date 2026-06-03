---
type: concept
title: Ingestion — Summarization vs Ontology Extraction & Archetypes
tags: [second-brain, ingestion, ontology]
source: "[[2026-06-02-brain-sense-design-discussion]]"
---

# Ingestion: Summarization vs Ontology Extraction

Two ingest strategies for a second brain, and how **archetypes** drive
divergence that powers [[team-brain-merging]].

## Two strategies
- **Summarization (Karpathy default).** Ingest produces "blind" summaries — no
  specific opinion imposed. Creates source/entity/concept pages from the raw
  material.
- **Ontology-based extraction.** Give the brain a defined **ontology** up front;
  ingest then extracts specific classes/relations instead of generic summaries.
  More opinionated and narrow; can construct entities not present in any single
  source (Asela's example: deriving shared *institutions* from a set of
  individual CVs).

## Archetypes
When creating an individual brain, pick an **archetype** — e.g. architect, design
thinker, QA engineer, security expert. The archetype shapes the ontology, so
different members capture different things from the *same* source (a security
expert extracts security concerns/decisions a developer wouldn't). This
**diversity is the point**: it gives the [[team-brain-merging|merge]] richer,
genuinely different material to reconcile.

## Why it matters for the goal
The aim is to capture **what is not in the code** — what's in the conversation
and "in the mind of the people doing the work."

## Related → [[second-brain-vs-rag]], [[team-brain-merging]], [[future-directions]]
