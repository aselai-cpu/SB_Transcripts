---
type: project
title: Brain Sense
status: active
client: "[[apec-ai-hackathon]]"
tags: [hackathon, second-brain, llm-wiki]
team: ["[[asela-illayapparachchi]]", "[[ameen-a]]", "[[annabel-tukiman]]"]
started: 2026-05
---

# Brain Sense

**Project hub.** A hackathon entry ([[apec-ai-hackathon]]) by team **"Three
A's"** building an LLM-powered second-brain product whose novel contribution is
**merging multiple individual second brains into a shared "team brain."**
Pitch framing: closing **[[knowledge-drift]]** — the gap between what the code
does and what the team believes it does.

## Origin & naming
Conceived 2026-05-19 ([[2026-05-19-brain-sense-ideation]]: "how can we build
our team second brain?"); named **Brain Sense** on 2026-05-20 (Ameen's
suggestion; team name "Three A's" from Annabel —
[[2026-05-20-brain-sense-naming-and-submission]]). Submission language: Python,
built with Claude.

## Concept
Each team member maintains a personal second brain (git repo + Obsidian + Claude
Code) with ingest / query / lint ([[second-brain-vs-rag]],
[[build-on-karpathy-llm-wiki]]). Members ingest sources independently; wikis
diverge ([[ingestion-archetypes-ontologies]]); the system reconciles them into
a team brain, surfacing alignment and contradictions ([[team-brain-merging]],
[[assertions-and-tensions]]), grounded in [[meta-ethnography-and-cis]]. The
larger layered vision (main → shadow → team → org brains) is in
[[brain-hierarchy]]; the POC is single-team only ([[scope-poc-single-team]]).
What it's *for*: [[team-brain-value-propositions]].

## Architecture — three brains (as built, 2026-06-08+)
1. **Peer (individual) brains** — one repo per member; flavor chosen at setup:
   summarization or ontology-based ([[brain-templates-two-flavors]]).
2. **Team Brain** — the team's intersubjectivity. Populated by a daily
   **stand-up sync** that queries each peer brain; answers decompose into
   assertions; conflicts surface as tensions for human resolution
   ([[record-conflicts-dont-auto-resolve]]). Member brains are cloned into the
   team brain's `raw/` and ingested with conflict resolution.
3. **Code Brain** — the objective pole ([[code-as-ground-truth]]): the code
   repo is cloned into its `raw/` and ingested into factual, Diátaxis-style
   wiki documentation.

(The earlier "three components" framing — Planner / Merger / Code analyzer —
evolved into this: the **Planner** wizard ([[brain-sense-planner]]) provisions
everything; the Merger became the stand-up sync + assertion pipeline.)

## Tech stack (as of 2026-06-09)
- **Local-first**: Docker Compose via **Colima** (Docker Desktop is on the TW
  banned-software list). No cloud needed for Round 1 — [[start-with-gcp]] is
  parked (GCP infra was approved 2026-06-03 via Neil; available later).
- Front-end React/Next.js; back-end Python **FastAPI**; **Postgres** (config +
  assertions); **Gitea** self-hosted git, one org per project
  ([[use-local-gitea]]).
- Built almost entirely by Claude + the **Superpowers** spec-driven plugin;
  docs via **Diátaxis**; **Playwright** E2E scenarios record WebM demo videos.
  ⚠️ Most code is unreviewed/vibe-coded — top priority before submission is
  hands-on developer dogfooding ([[2026-06-09-brain-sense-morning-sync]]).
- Test data: synthetic 30-day team transcripts
  ([[simulated-team-data-for-merging]]).
- PII: GitLeaks/TruffleHog-style **Claude pre-commit hooks**
  ([[pii-guardrail-at-merge]]).

## Milestones
- **Round 1 submission: Friday 2026-06-12, 22:59 Pacific** (possible extension
  to 06-15 — not relied on). Format: **5-minute demo video** of the prototype;
  organizers advise no slides (team keeps 1–2 infographics). Top 5 per region
  advance.
- Internal plan: video Wednesday 06-10, fixes by Thursday 06-11 (Annabel flies
  to the US Thursday morning; Ameen possibly in office Thursday).
  ⚠️ Slipped: 06-10 went to *planning* the video (storyboard agreed, deck
  condensed to 15 slides `pitch.html`) — recording still pending
  ([[2026-06-10-brain-sense-video-planning]]). Consolidated timed plan:
  [[round1-presentation-plan]].
- Submission: video recorded on **Zoom** (form expects a Zoom URL); code in a
  **Neo (company) repo**, per organizer Matt.
- Demo = dogfooding Brain Sense on itself: team brain from the team's own
  conversation logs; code brain from the Brain Sense codebase
  ([[dogfood-individual-brains-then-merge]]) — including ingesting the 06-10
  meeting's own transcript to generate the video plan.

## Team → [[asela-illayapparachchi]], [[ameen-a]], [[annabel-tukiman]]
## Meetings → [[2026-05-19-brain-sense-ideation]], [[2026-05-20-brain-sense-naming-and-submission]], [[2026-06-02-brain-sense-design-discussion]], [[2026-06-03-brain-sense-ontology-deep-dive]], [[2026-06-04-brain-sense-merging-strategies]], [[2026-06-08-brain-sense-prototype-walkthrough]], [[2026-06-09-brain-sense-morning-sync]], [[2026-06-09-brain-sense-pitch-review]], [[2026-06-10-brain-sense-video-planning]]
## Decisions → [[build-on-karpathy-llm-wiki]], [[core-novelty-brain-merging]], [[zoom-transcripts-primary-source]], [[scope-poc-single-team]], [[start-with-gcp]], [[dogfood-individual-brains-then-merge]], [[adopt-ontology-based-ingestion]], [[pii-guardrail-at-merge]], [[simulated-team-data-for-merging]], [[use-local-gitea]], [[record-conflicts-dont-auto-resolve]], [[brain-templates-two-flavors]]
