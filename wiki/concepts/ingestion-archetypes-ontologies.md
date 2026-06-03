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

## Building the ontology (concrete method, 2026-06-03)
1. **Research first** — auto-download + ingest relevant papers into a research
   brain (ontology alignment, context engineering survey, CIS, meta-ethnography,
   storytelling/organizational practices, end-to-end ontology learning).
2. **Competency questions (CQs)** — generate questions the brain must answer
   (e.g. "what domains/technology does the developer have expertise in?"); each
   reveals entities to capture (domain, technology…).
3. **Derive classes** from the CQs, export a **TTL (Turtle)** file (reference
   only) and a **visual graph** (built in Claude Playground).

### Ontology classes & relations (draft)
- **Person → Developer** (subclass); has **Expertise** on a **Domain**/**Technology**;
  has **ExpertiseClaim**s (about a domain or another person).
- **Project → Task → Component**; **Decision** about a component, with
  **Alternatives** + **Rationale** (incl. why alternatives were dropped).
- **Conversation** has **Utterance**s, involves **Person**, yields **Insight**s.
- **Insight** = heuristic / gotcha / **Story** (a story involves a person).
- **TacitKnowledge** (see [[tacit-knowledge]]); **provenance mandatory** — every
  statement attributed to someone.

### Tacitness metrics (captured per concept)
- **Register**: vernacular / procedural / normative / factual / narrative
- **Stance**: factual / suggested / uncertain / contended
- **Social level**: individual / group / organizational

This is a *non-strict* ontology — it supplies concepts to capture, not rigid
schema enforcement. See [[adopt-ontology-based-ingestion]].

## Related → [[second-brain-vs-rag]], [[team-brain-merging]], [[tacit-knowledge]], [[code-as-ground-truth]], [[adopt-ontology-based-ingestion]], [[future-directions]]
