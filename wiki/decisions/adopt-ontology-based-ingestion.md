---
type: decision
title: Build an ontology-based (opinionated) LLM-wiki variant
date: 2026-06-03
status: in-progress
project: "[[brain-sense]]"
source: "[[2026-06-03-brain-sense-ontology-deep-dive]]"
---

# Decision: Adopt ontology-based ingestion (alongside basic)

**Decision.** Build a second, **opinionated** LLM-wiki prompt that ingests via a
**defined ontology** (extracting specific classes/relations + tacitness metrics),
in parallel with the basic summarization wiki — then compare the two.

**Why.** Basic summarization produces "blind" pages; an ontology makes ingestion
project-specific and captures decisions, rationale, alternatives, claims, and the
*tacitness* of statements — far richer material for [[team-brain-merging]] and
[[code-as-ground-truth|claim verification]].

**How.** Research relevant papers → generate **competency questions** → derive an
ontology (exported as TTL + a visual graph) → fold it into a revised LLM-wiki
prompt with the same ingest/query/lint commands. Not a strict ontology — it
supplies concepts to capture. Details on [[ingestion-archetypes-ontologies]].

**Status.** Prompt drafted; needs fixes/clarity. Goal: demo basic vs ontological
ingestion side by side.

> ⚠️ Updated 2026-06-09: softened from "the variant we build" to **one of two
> user-selectable flavors** — the wizard offers summarization vs ontology at
> team-creation time, with template repos for both
> ([[brain-templates-two-flavors]], per
> [[2026-06-09-brain-sense-morning-sync]]).

## Related → [[ingestion-archetypes-ontologies]], [[brain-templates-two-flavors]], [[tacit-knowledge]], [[brain-sense]]
