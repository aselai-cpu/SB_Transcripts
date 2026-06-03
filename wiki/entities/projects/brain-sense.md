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
diverge (confirmed in dogfooding). A central **Merger** reconciles them into a
team brain, surfacing alignment and contradictions ([[team-brain-merging]]),
grounded in [[meta-ethnography-and-cis]]. What it's *for*:
[[team-brain-value-propositions]].

## Architecture — three components
1. **Second brain / ingestion** (per person) — Obsidian + Claude Code, git repo;
   basic or [[ingestion-archetypes-ontologies|ontology-based]] ingestion.
2. **Merger / conflict handler** — central app, scheduled or triggered; reads the
   individual repos, merges into the team brain, raises misalignment/conflict
   notifications (with a [[pii-guardrail-at-merge|PII guardrail]]). "The main
   application."
3. **Code analyzer** — verifies conversational claims against the codebase as
   ground truth ([[code-as-ground-truth]]). "Where AI works comes in."

Plus a **Setup wizard** — the [[brain-sense-planner]]: describe project, add
members, members pick archetypes → creates GitHub team + individual repos +
initial scaffolding. (Asela to spec + build via Claude/Superpowers.)

## Repo & sync notes
- Individual brains = own GitHub repos (text files, small; PDFs grow size).
- Auto-sync via Claude **hooks** or **cron** (commit/push on a schedule).
- **Privacy TBD**: public first; private needed for Singapore public-sector work.
  GitLab/Bitbucket fallback if GitHub auto-repo/PR creation is blocked.
- Optional **`peers/` folder** — sync peers' brains in (like `raw/`) to "converse
  with your peers."

## Tech stack
- Storage: GitHub. Local-first on **Docker**; deploy containers to GCP/AWS.
- Cloud: GCP first ([[start-with-gcp]]); AWS beach account as a fallback.
- Built on the Karpathy LLM-wiki pattern ([[build-on-karpathy-llm-wiki]]);
  ontology variant per [[adopt-ontology-based-ingestion]].
- Merge logic implemented as Claude **skills** (e.g. reciprocal-comparison/CIS).
- Tools in use: Whisper (voice), Claude Playground (ontology viz), Playwright
  (records WebM UI demos).

## Milestones
- **Round 1: video demo**, last day to publish **12 June** (Pacific). Top 5 per region advance.
- Dogfood first: [[dogfood-individual-brains-then-merge]].

## Team → [[asela-illayapparachchi]], [[ameen-a]], [[annabel-tukiman]]
## Meetings → [[2026-06-02-brain-sense-design-discussion]], [[2026-06-03-brain-sense-ontology-deep-dive]]
## Decisions → [[build-on-karpathy-llm-wiki]], [[core-novelty-brain-merging]], [[start-with-gcp]], [[dogfood-individual-brains-then-merge]], [[adopt-ontology-based-ingestion]], [[pii-guardrail-at-merge]]
