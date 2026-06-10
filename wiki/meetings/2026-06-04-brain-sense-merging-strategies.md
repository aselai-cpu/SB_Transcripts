---
type: meeting
title: Brain Sense — Merging Strategies & Planner POC Demo
date: 2026-06-04
client: "[[apec-ai-hackathon]]"
tags: [merging, planner, test-data, pii]
sources: ["[[raw/transcripts/GMT20260604-070058_Recording.transcript.vtt]]"]
duration: ~1h 12m
attendees: ["[[ameen-a]]", "[[annabel-tukiman]]", "[[asela-illayapparachchi]]"]
---

# 2026-06-04 — Merging Strategies & Planner POC Demo

Working session making the merge concrete: Asela demoed a **Planner web-app
POC** built 2026-06-03 ([[brain-sense-planner]]), the team converged on two
merging strategies, concretized the PII mechanics, and agreed to generate
**fictional 30-day team transcripts** to test merging
([[simulated-team-data-for-merging]]).

## Summary
Before Asela joined (~11 min late), Ameen and Annabel aired open worries: how
merging filters non-work content (e.g. Formula 1 — no conflicts, so naive
conflict-based merging lets it through) and whether an LLM can link entities
across brains using different vocabulary. Asela then demoed the Planner
(Dockerized React/Next.js + FastAPI + Postgres; setup wizard with repo links,
GitHub token, members, and a downloadable **brain.zip** template), sketched the
peer-brains → **Team Brain** ("an intersubjectivity of the team") + **Code
Brain** architecture, and debriefed the 2026-06-03 AIWorks session. Research
areas were split for 2026-06-05.

## Key points
- **Merging strategy 1 — Venn commonality** (Ameen): push only the *common*
  domain content into an intermediary brain; sidesteps conflict management and
  naturally excludes personal/irrelevant info ([[team-brain-merging]]).
- **Merging strategy 2 — query-driven, stand-up-aligned** (Asela): the team
  brain asks each peer brain a predefined question set (what did you do,
  blockers, meetings); stand-up statuses insert directly as records; the LLM
  finds commonality — "we don't technically figure it out." Requires spawning a
  Claude subagent per peer brain: "orchestrate a meeting between brains, in an
  agentic way."
- **Obsidian over graph DB**: markdown is a *human-readable* brain; Neo4j is
  technical. Ontology deliberately non-rigid (tacitness metadata where relevant).
- **PII mechanics** ([[pii-guardrail-at-merge]]): redact at merge (local
  retention optional); expose/deny **manifest**; pre-merge privacy review as a
  Claude **hook**; candidate GDPR/HIPAA/repo-scanning tool integration.
- **Consent rule**: whole-team Zoom meetings ingest directly into the team
  brain; 1:1/pair sessions only via individual brains.
- **AIWorks debrief** (Asela): code-to-spec + spec-to-code with "sensible
  defaults" modules; Brain Sense could diff the team's intersubjective
  understanding against AIWorks-generated code.
- **Cost guidance**: TW Claude sub ≈ $100/person/month → use **Haiku** for
  story generation, Sonnet for the final dataset, Opus only for deep work.
- **Infra**: GCP setup emails from **Neil** arrived 2026-06-03; Amber looped in;
  infra request + GitHub access appear approved ([[start-with-gcp]]).
- **Repos**: consolidate (brain-sense UI, research/ontology, notebook) into a
  monorepo eventually.
- ⚠️ Asela was recorded as **on leave from 4 June**, yet attended fully and took
  work for 2026-06-05 — leave = travel, still contributing (see
  [[asela-illayapparachchi]]).
- Side notes: Ameen finished Anthropic cert courses 2–3; his Claude CLI was
  quarantined by **Sentinel** after a Puppeteer MCP scraping run. Annabel
  fire-fighting a security issue on her beach project (crosswords tool).

## Decisions
- **[[simulated-team-data-for-merging]]** — generate a fictional team's 30 days
  of transcripts (Haiku) to test merging.
- Query-driven stand-up merging as the first merge strategy.
- PII redacted at merge; manifest + hook enforcement.
- Consent-based ingestion routing (team meetings direct; 1:1 via individuals).

## Action items (as of this meeting)
- Ameen: generate mock transcripts (check MiroFish export; use Haiku) — by 06-05.
- Annabel: research programmatic GitHub repo creation/management; try deploying
  the Docker instance on GCP — by 06-05.
- Asela: explore how the team brain queries peer brains and merges answers.
- All: hackathon session 06-05 2 PM; team sync 3 PM.

## People → [[asela-illayapparachchi]], [[ameen-a]], [[annabel-tukiman]]
## Related → [[brain-sense]], [[brain-sense-planner]], [[team-brain-merging]], [[2026-06-08-brain-sense-prototype-walkthrough]]
