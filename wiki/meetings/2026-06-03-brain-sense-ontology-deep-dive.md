---
type: meeting
title: Brain Sense Ontology Deep-Dive
date: 2026-06-03
client: "[[apec-ai-hackathon]]"
project: "[[brain-sense]]"
tags: [hackathon, ontology, tacit-knowledge, design]
participants: ["[[asela-illayapparachchi]]", "[[ameen-a]]", "[[annabel-tukiman]]"]
sources: ["[[raw/transcripts/GMT20260603-022727_Recording.transcript.vtt]]"]
duration: ~1h15
follows: "[[2026-06-02-brain-sense-design-discussion]]"
---

## Summary
Follow-up to the [[2026-06-02-brain-sense-design-discussion|first design
discussion]]. Reviewed dogfood results (independent ingests genuinely diverge),
clarified the team brain's **value propositions**, and went deep on
**ontology-based ingestion** with its theoretical grounding ([[tacit-knowledge]],
[[code-as-ground-truth]], [[team-psychology-and-intersubjectivity]]). Settled a
three-component architecture and several infra questions.

## Dogfood results
- Asela ingested the prior transcript with the **basic** prompt → pages created;
  VTT isn't rendered in Obsidian (not markdown); names picked up from the VTT.
- **Annabel's ingest diverged**: skipped plan mode, and people landed directly
  under `entities/` rather than `entities/people/`. Concrete evidence for the
  divergence that [[team-brain-merging]] must reconcile.
- Off-topic opening got captured → **PII** concern → [[pii-guardrail-at-merge]].

## Value propositions (what the team brain is for)
See [[team-brain-value-propositions]]: onboarding, project resurrection after a
pause, fixing misunderstandings via merge alerts, claim-verification against
code, and spec-gap detection (code2spec / spec2code).

## Ontology-based ingestion
See [[ingestion-archetypes-ontologies]] (now expanded). Asela built a research
brain (auto-downloaded + ingested papers on ontology alignment, context
engineering, CIS, meta-ethnography, storytelling), generated **competency
questions**, derived an **ontology** (Person/Developer, Expertise, Domain,
Technology, Project, Component, Task, Decision, Rationale, Alternatives, Insight,
Conversation, Utterance, Claim, TacitKnowledge), exported a **TTL** file and a
visual graph (Claude Playground). New **tacitness metrics** per concept: register,
stance, social level; **provenance mandatory**.

## Theory grounding
- [[tacit-knowledge]] — codebase = explicit; conversation = tacit; capture the tacit.
- [[code-as-ground-truth]] — Kant's noumenon/phenomenon; code = objective truth.
- [[team-psychology-and-intersubjectivity]] — Big Five / MBTI / Jung; intersubjectivity.

## Architecture & infra
- **Three components**: second brain / ingestion → merger / conflict handler →
  **code analyzer** (claim-vs-code). Detail on [[brain-sense]].
- Individual brains = own GitHub repos; auto-sync via Claude **hooks** or **cron**.
- Privacy TBD (public first; Singapore public-sector sensitivity flagged by
  [[annabel-tukiman]]); GitLab/Bitbucket fallback if GitHub auto-repo is blocked.
- New **`peers/` folder** idea — sync peers' brains in, like `raw/`.
- **Brain Sense Planner** website to generate team brains; Asela to spec + build
  via Claude/Superpowers.

## Decisions
- [[adopt-ontology-based-ingestion]]
- [[pii-guardrail-at-merge]]

## Logistics
- Round 1 video — **last day 12 June**. Need a POC + artifacts; possible mentor
  feedback. Next meeting **2026-06-04 15:30**.
- Tools surfaced: Whisper, Claude Playground, **Playwright** (records WebM UI demos).

## Action items
- **[[asela-illayapparachchi]]**: finalize the ontology-based LLM-wiki prompt;
  spec + build the Brain Sense Planner via Claude; share Playwright WebM demos;
  produce a POC/artifacts before 12 June.
- **[[annabel-tukiman]]**: continue infra; work a separate project security fix.
- **[[ameen-a]]**: continue building his brain; Anthropic course.

## People → [[asela-illayapparachchi]], [[ameen-a]], [[annabel-tukiman]]
## Related → [[brain-sense]], [[2026-06-02-brain-sense-design-discussion]], [[future-directions]]
