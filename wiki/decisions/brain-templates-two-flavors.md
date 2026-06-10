---
type: decision
title: Six brain templates; flavor (summarization vs ontology) chosen per team
date: 2026-06-09
status: decided
project: "[[brain-sense]]"
source: "[[2026-06-09-brain-sense-morning-sync]]"
---

# Decision: Brain templates × two flavors

**Decision.** The Planner wizard instantiates brains from **six pre-built
template repositories** — three brain types (individual / team / code) × two
ingestion flavors (**default summarization** vs **ontology-based**) — instead
of generating brains from scratch. The user picks the flavor at **team-creation
time** and everything downstream aligns to it.

**Why.** Generating brains from scratch is slow, token-heavy, and
non-deterministic; templates give every brain the right LLM-wiki structure
(pre-created, empty of information) instantly. Making ontology a *choice*
softens [[adopt-ontology-based-ingestion]] from "the variant we build" to one
of two supported modes — the pitch presents both ("summarization brain =
original Karpathy idea; ontology-aware brain = more queryable").

**How.** Asela built the 6 repos on 2026-06-08 (three LLM-wiki prompts —
peer/team/code — sharing a similar structure; the code-brain prompt instructs
**factual, not creative** ingestion into Diátaxis-style docs). Plus a bootstrap
script that interviews the user ("what is the project about, what are your
opinions"). Templates pushed into the codebase so the wizard can create the
code-brain repo ([[2026-06-09-brain-sense-pitch-review]]).

## Related → [[brain-sense-planner]], [[adopt-ontology-based-ingestion]], [[ingestion-archetypes-ontologies]], [[code-as-ground-truth]]
