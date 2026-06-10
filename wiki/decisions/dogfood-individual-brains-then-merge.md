---
type: decision
title: Dogfood — each member builds a brain, then attempt a local merge
date: 2026-06-02
status: decided
project: "[[brain-sense]]"
source: "[[2026-06-02-brain-sense-design-discussion]]"
---

# Decision: Dogfood individual brains, then merge locally

**Decision.** Before building the Merger, the team **dogfoods**: all three create
their own second brain and independently ingest (a) this meeting's transcript and
(b) their own second-brain learnings. Next session, attempt a **local merge**
(no internet) to get a tangible feel for what the product does.

**Why.** Fastest way to see real divergence between brains and validate the merge
concept hands-on, with low setup cost.

**How.** Use the Karpathy LLM-wiki prompt to create a summarization brain (the
ontology brain comes later). Keep dogfood scope project-focused (per
[[ameen-a]]'s suggestion) rather than ingesting random material, so divergence
stays meaningful.

> Update (2026-06-04): real dogfooding data accumulated too slowly (Ameen and
> Annabel hadn't used their brains yet), so it was **supplemented** by
> AI-generated fictional team data ([[simulated-team-data-for-merging]]).
> Update (2026-06-09): dogfooding returned as the demo strategy — Brain Sense
> runs on itself (team brain from the team's own conversation logs; code brain
> from the Brain Sense codebase) — [[2026-06-09-brain-sense-morning-sync]].

## Related → [[brain-sense]], [[team-brain-merging]], [[build-on-karpathy-llm-wiki]], [[simulated-team-data-for-merging]]
