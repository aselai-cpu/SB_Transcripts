---
type: concept
title: Brain Hierarchy (main → shadow/project → team → org)
tags: [second-brain, architecture, privacy]
source: "[[2026-05-20-brain-sense-naming-and-submission]]"
---

# Brain Hierarchy

[[asela-illayapparachchi]]'s layered architecture for how brains relate,
presented in the 2026-05-20 vision walkthrough. Only the bottom two layers are
in POC scope ([[scope-poc-single-team]]); the rest is future vision
([[future-directions]]).

## Layers
1. **Private main brain** — one per person; contains a "soul" of principles /
   philosophies / ethics (analogous to a Soul.md). Never shared directly.
2. **Project / "shadow" brains** — spawned from the main brain via a
   **manifest/filter** (e.g. exclude `morals.md`). Contextual: contain only
   what's relevant to that team; can override personal preferences (MVP-first
   team vs personal SOA taste) without compromising core principles; multiple
   can coexist (e.g. a parallel CSIT project brain); learnings can be
   selectively promoted back to the main brain.
3. **Team brain** — synthesized from members' shadow brains
   ([[team-brain-merging]]); the team's intersubjectivity
   ([[team-psychology-and-intersubjectivity]]).
4. **Department / organization brains** — team brains promote upward,
   propagating intersubjectivity "layer by layer."

## Why a shadow brain (not main → team directly)?
Answering [[annabel-tukiman]]: the project brain evolves independently, keeps
the main brain unpolluted ("I don't want to bring everything as baggage"),
supports parallel projects, and gives the person control over what each team
sees — the privacy boundary that later hardened into
[[pii-guardrail-at-merge]].

## Operations (2026-05-20 vocabulary)
ingest / query / **promote** (push up a layer) / **inherit** (pull down) /
**sync-check** — later simplified to the Karpathy ingest/query/lint trio plus
the stand-up sync ([[assertions-and-tensions]]).

## Related → [[brain-sense]], [[team-brain-merging]], [[future-directions]], [[scope-poc-single-team]]
