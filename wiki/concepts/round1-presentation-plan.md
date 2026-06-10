---
type: concept
title: Round 1 — 5-Minute Presentation Plan
date: 2026-06-10
tags: [pitch, video, deliverable, filed-query]
project: "[[brain-sense]]"
sources: ["[[2026-06-10-brain-sense-video-planning]]", "[[2026-06-09-brain-sense-pitch-review]]", "[[apec-ai-hackathon]]"]
---

# Round 1 — 5-Minute Presentation Plan

Filed query result (2026-06-10): a timed presentation plan synthesized from the
team's own decisions — the [[2026-06-10-brain-sense-video-planning]] storyboard,
the [[2026-06-09-brain-sense-pitch-review]] deck, and the format constraints on
[[apec-ai-hackathon]]. This is effectively the consolidated video structure the
team intended to generate by ingesting the 06-10 transcript.

**Format constraints**: 5-minute demo video, recorded on **Zoom** (form expects
a Zoom URL — no editing, so rehearse), organizers said *no slides, demo the
prototype* — keep at most 1–2 infographics. Judging emphasis: **the idea and
the functionality**.

## 0:00–1:00 — Problem: knowledge drift (hard cap at 1 minute)
Ameen's rule: *"if we explain it for more than a minute, that means we don't
have a very clear statement."*
- Hook: **"Code is objective, but understanding is subjective — and that gap
  is where bugs, rework, and bad decisions are born."** ([[knowledge-drift]])
  Deliberately universal: drift is a problem for *every* software team, not
  just AI-assisted ones.
- Escalation: this has always been true — **AI just turns the dial up**. "Not
  because AI writes bad code, but because it writes code faster than the team
  can understand it." (And AI is also how we close the gap — sets up the demo.)
- Drift is silent, it compounds, and it's named **cognitive debt** (analog of
  technical debt); cite industry studies on the AI era (copy-paste up,
  refactoring down, churn up — verify the exact source/numbers before putting
  them on camera, else keep it qualitative).
- Best evidence: *teams everywhere now ship working, AI-generated code that no
  human has fully read* — verified by tests and demos, understood by no one in
  depth. The understanding gap is already in production across the industry.
- One infographic: the three-brain diagram — code brain = objective, individual
  brains = subjective, team brain = intersubjective.

## 1:00–3:30 — Live demo (~2.5 min)
Use **pre-run projects** (some with conflicts, some without) so setup is shown
once and conflicts are guaranteed on camera.
1. **~20s — Planner wizard**: one screen → project + members → Gitea org with
   team-brain, code-brain, member repos auto-provisioned; flavor choice
   (summarization vs ontology) ([[brain-sense-planner]],
   [[brain-templates-two-flavors]]).
2. **~20–30s — Obsidian peer brain**: "the de facto UI for the second brain,"
   true to the Karpathy lineage; show the team's own dogfooded Brain Sense
   brain and the ontology at a glance. **Plus PII protection**: personal stays
   personal — sensitive data (emails, phone numbers, cards, IPs) is
   automatically scrubbed at three pipeline points before anything leaves the
   peer brain, so nothing private ever reaches the team brain, the database,
   or a published report ([[pii-guardrail-at-merge]]).
3. **~40s — Stand-up sync**: scheduled sync queries each peer brain
   (yesterday/today/blockers) → assertions extracted → **a conflict surfaces**
   ([[assertions-and-tensions]]).
4. **~30s — Resolution**: in-app notification → team lead resolves with an
   explanation; hard rule — *disagreements are never silently merged*
   ([[record-conflicts-dont-auto-resolve]]). One breath on the taxonomy:
   member↔member, team↔individual, team↔code ("the team has a drifted
   understanding about the code").
5. **~30s — Cross-brain querying**: ask the team brain and the code brain a
   question (Annabel's reminder — don't drop this feature).

## 3:30–4:15 — Why this isn't "just AI" (judge-proofing)
- Differentiation in one pass: Confluence wikis are manual and decay;
  **Glean**/RAG-over-code is objective-only; **Notebook LM** answers but never
  creates knowledge; Stack Overflow is disconnected Q&A. Brain Sense connects
  the subjective + intersubjective layers *grounded in objective truth*
  ([[second-brain-vs-rag]]).
- That grounding is the **implicit hallucination answer** (deliberate decision:
  no dedicated hallucination slide); claims are *supported / contradicted /
  not covered* against the code.
- Guardrails: one-line callback to the PII scrubbing already shown in the demo
  (step 2) — "and as you saw, nothing private ever leaves the individual
  brain" — judges will probe exactly this (Ameen).

## 4:15–5:00 — Future vision + close
- Three fast bets ([[future-directions]]): simulate the team before reality
  (member leaves, new joiner), "onboarding by story," and scaling team →
  department → organizational brains ([[brain-hierarchy]]).
- Closing line: **"Your team already knows more about the code than your
  codebase shows — so let's stop losing it."**

## Pre-recording checklist (from 2026-06-10)
- Fix UI regressions: stray "GPT" labels, localhost references,
  Playwright-overwritten stand-up questions.
- Each member rehearses the 5-minute delivery individually on Zoom.
- Code in a **Neo (company) repo**; submit by **2026-06-12, 22:59 Pacific**.

## Related → [[brain-sense]], [[knowledge-drift]], [[2026-06-10-brain-sense-video-planning]], [[2026-06-09-brain-sense-pitch-review]]
