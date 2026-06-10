---
type: meeting
title: Brain Sense — Weekend Prototype Walkthrough (Gitea, assertions, conflicts)
date: 2026-06-08
client: "[[apec-ai-hackathon]]"
tags: [prototype, gitea, conflicts, demo]
sources: ["[[raw/transcripts/GMT20260608-022955_Recording.transcript (1).vtt]]"]
duration: ~1h 12m
attendees: ["[[asela-illayapparachchi]]", "[[ameen-a]]", "[[annabel-tukiman]]"]
---

# 2026-06-08 — Weekend Prototype Walkthrough

Asela (remote from Sri Lanka, working through his leave) demoed a substantial
**weekend prototype** built largely by letting Claude (with the Superpowers
spec-driven plugin) implement everything: front-end + back-end + self-hosted
**Gitea** in Docker Compose, with peer brains, a **Team Brain**, a **Code
Brain**, stand-up syncing, **assertion extraction**, and conflict ("tension")
detection ([[assertions-and-tensions]]).

## Summary
The team walked sequence diagrams (`peer/{id}/ask-question` → clone repo → spawn
agent → answer), inspected a detected conflict (simulated user Bob's assertion
85 vs 87), identified the unimplemented resolution flow, and decided to drop
GitHub entirely for **local Gitea** ([[use-local-gitea]]). They split tasks for
the final sprint and discovered live that **Docker Desktop is on the
Thoughtworks banned-software list** → switch to **Colima**.

## Key points
- **Gitea replaces GitHub** ([[use-local-gitea]]): fully local, no PATs/API
  keys, low memory; supersedes Annabel's GitHub-PAT research and parks remote
  hosting ([[start-with-gcp]]) for Round 1.
- **Three-brain naming settled**: peer (second) brains, **Team Brain**, **Code
  Brain** — "team brain gives the meaning much easily."
- **Stand-up sync** populates the team brain: 3 questions (yesterday / today /
  blockers); candidate extra question "what are your learnings today?";
  individual Q&A also ingests back, then syncs periodically.
- **Conflicts detected, not resolved** ([[record-conflicts-dont-auto-resolve]]):
  "it doesn't resolve, it just records everything." Target design: a resolution
  record referencing assertion IDs + explanation. Team lead (team-brain creator)
  resolves; involved individuals get notified — **in-app only**, no GChat.
- **Code Brain rationale**: the team brain "can divert from the reality"; the
  code brain is "the actual reality" — ontology-prompted, human-friendly wiki
  docs from code ([[code-as-ground-truth]]).
- **Three LLM-wiki prompts needed** (peer/team/code), each with summarizing vs
  ontology-extraction flavors → done next day ([[brain-templates-two-flavors]]).
- **Assertions live in Postgres** (sync ID, member ID, answer ID, text), not in
  the brain repos; resolved assertions should flow into the team-brain wiki
  (not built yet).
- **Testing/demo infra**: Playwright E2E scenarios record WebM videos; Ameen's
  synthetic 30-day transcripts (with injected noise — coffee chat, Arsenal)
  from [[simulated-team-data-for-merging]]; docs generated with **Diátaxis**.
- **Differentiation vs Notebook LM**: Brain Sense *synthesizes new knowledge* —
  Q&A rationale trails persist and the brain evolves ([[second-brain-vs-rag]]).
- **API key blocked** until midnight Pacific = ~3 PM SGT that day; Asela
  meanwhile reused a CSIT/AIFSD workspace key.
- **Docker Desktop banned** at Thoughtworks (licensing); fallback **Colima**
  (Annabel already on it). Postman ban cited as precedent.
- Staffing: Ameen released from IMDA (clearance too slow), heading to an ESG
  project, asked to prep for coding tests — availability in flux.

## Decisions
- **[[use-local-gitea]]** — self-hosted Gitea in Docker; one org per project
  (team-brain repo + code-brain repo + one repo per member); backend
  auto-creates repos; UI simplified (no repo URLs/PATs).
- **[[record-conflicts-dont-auto-resolve]]** — record tensions, notify, human
  resolves (team lead for team-brain conflicts).
- Notifications stay in the web app; demo bar ≈ four working functionalities.
- Local dev on Colima (Docker Desktop banned).

## Action items (as of this meeting)
- Ameen: automate Gitea org/repo creation; simplify wizard UI.
- Annabel: Team Brain sync UI (markdown formatting, member names on
  assertions); Playwright multi-day sync scenarios incl. Bob-vs-Alice
  conflicts; enable talking to team/code brains.
- Asela: create the three LLM-wiki prompts / brain init structures.
- All: pick up hackathon Claude API key ~3 PM SGT; switch to Colima; follow-up
  meeting 4–5 PM same day.

## People → [[asela-illayapparachchi]], [[ameen-a]], [[annabel-tukiman]]
## Related → [[brain-sense]], [[assertions-and-tensions]], [[2026-06-04-brain-sense-merging-strategies]], [[2026-06-09-brain-sense-morning-sync]]
