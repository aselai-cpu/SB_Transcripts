---
type: project
title: Brain Sense
status: active
client: "[[apec-ai-hackathon]]"
tags: [hackathon, second-brain, llm-wiki]
team: ["[[asela-illayapparachchi]]", "[[ameen-a]]", "[[annabel-tukiman]]"]
started: 2026-06
---

# Brain Sense

**Project hub.** A hackathon entry ([[apec-ai-hackathon]]) building an
LLM-powered second-brain product whose novel contribution is **merging multiple
individual second brains into a shared "team brain."**

## Concept
Each team member maintains a personal second brain (git repo + Obsidian + Claude
Code) with three operations — ingest, query, lint ([[second-brain-vs-rag]]).
Members ingest the same sources independently; because of model randomness and
different [[ingestion-archetypes-ontologies|archetypes/ontologies]], their wikis
diverge. A central **Merger** reconciles them into a team brain, surfacing
alignment and contradictions ([[team-brain-merging]]), grounded in
[[meta-ethnography-and-cis]].

## Architecture (as discussed)
1. **Individual second brain** (per person) — Obsidian + Claude Code, git repo.
2. **Merger** — central app, scheduled or triggered; reads the individual repos,
   merges into the team brain, raises misalignment/conflict notifications.
   Considered "the main application."
3. **Setup wizard / website** — describe project, add members, members pick
   archetypes → creates GitHub team + individual repos + initial scaffolding.
4. **Value-added analytics** — see [[future-directions]].

## Tech stack
- Storage: GitHub. Local-first on **Docker**; deploy containers to GCP/AWS.
- Cloud: GCP first ([[start-with-gcp]]); AWS beach account as a fallback.
- Built on the Karpathy LLM-wiki pattern ([[build-on-karpathy-llm-wiki]]).
- Merge logic implemented as Claude **skills** (e.g. reciprocal-comparison/CIS).

## Milestones
- **Round 1: video demo**, due ~June 11–12 (Pacific). Top 5 per region advance.
- Dogfood first: [[dogfood-individual-brains-then-merge]].

## Team → [[asela-illayapparachchi]], [[ameen-a]], [[annabel-tukiman]]
## Meetings → [[2026-06-02-brain-sense-design-discussion]]
## Decisions → [[build-on-karpathy-llm-wiki]], [[core-novelty-brain-merging]], [[start-with-gcp]], [[dogfood-individual-brains-then-merge]]
