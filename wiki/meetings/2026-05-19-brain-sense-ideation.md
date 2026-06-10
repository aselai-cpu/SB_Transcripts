---
type: meeting
title: Brain Sense Ideation — "How can we build our team second brain?"
date: 2026-05-19
client: "[[apec-ai-hackathon]]"
tags: [ideation, origin, hackathon]
sources: ["[[raw/transcripts/GMT20260519-095452_Recording.transcript.vtt]]"]
duration: ~40 min
attendees: ["[[asela-illayapparachchi]]", "[[ameen-a]]", "[[annabel-tukiman]]"]
---

# 2026-05-19 — Brain Sense Ideation (origin meeting)

**The origin meeting of [[brain-sense]]** (not yet named). Asela pitched the
"second brain → team brain" concept; the team agreed to adopt it as their
hackathon project. This meeting is the *source* of what later became
[[core-novelty-brain-merging]] and [[dogfood-individual-brains-then-merge]].

## Summary
Asela's motivating problem: project knowledge is lost when projects end (~20–30%
gets documented). His proposal: each member maintains a personal second brain
(per the Karpathy prompt, in Obsidian — [[build-on-karpathy-llm-wiki]]); a
harness merges them into a team brain via a **Git pull-request-style promotion
workflow** ("elect/promote" concepts from individual brains to the team brain).
Ameen scoped it down ("multiple second brains converging into one — that's
all"); Annabel raised data-privacy concerns and connected it to her earlier
"learning loop" idea. They agreed to start with Zoom transcripts and meet the
next day to set up everyone's brains.

## Key points
- **Subjective vs objective wiki** (Asela): the second brain is deliberately
  *subjective* — team conversations may be factually wrong, so it must not
  masquerade as documentation. A fact-check job could diff it against the code →
  the seed of [[code-as-ground-truth]].
- **Differentiation from Glean** (Asela): Glean is enterprise *search*; a second
  brain is a *synthesizer* that creates new content ([[second-brain-vs-rag]]).
- **Knowledge decay** (Ameen): wiki pages are only up-to-date at creation;
  continuous ingestion fixes that.
- **Consent workflow** (Ameen): a merge PR tags all conversation participants —
  5 people in a conversation ⇒ 5 approvals; any refusal blocks that info from
  the team brain. Plus redaction and RBAC on queries → forerunner of
  [[pii-guardrail-at-merge]].
- **AI Works tie-in**: spec-to-code now, code-to-spec as Phase 2; the team brain
  "aligns human to the AI."
- **Far-fetched extensions** (Asela): Jungian archetype agents, team-dynamics
  simulation, org-level intersubjectivity, conversing with someone's brain →
  [[future-directions]].
- Annabel's **learning loop** idea (common mistakes, agent failures/corrections)
  folds in; Asela argued Zoom transcripts still capture most of it.
- ⚠️ Timeline as understood here: Asela said "we have another 11 days" (→ ~30
  May) — superseded by the confirmed **12 June** Round 1 deadline
  ([[apec-ai-hackathon]]).

## Decisions
- Adopt the **second brain → team brain** concept as the hackathon project
  (→ [[core-novelty-brain-merging]]).
- Scope the POC to individual brains + merging into one team brain.
- **[[zoom-transcripts-primary-source]]** — Zoom transcripts first; opinionated
  about Obsidian.
- PR-style consent/approval direction for promotion to the team brain.

## Action items (as of this meeting)
- All: meet 2026-05-20 2 PM to set up second brains (Asela to send invite).
- Asela: help set up brains; share this transcript for ingestion; try Claude for
  architecture/entity diagrams and an ontology.
- Ameen: research the product he had demoed (name garbled, "Hyperspelled"-like).

## People → [[asela-illayapparachchi]], [[ameen-a]], [[annabel-tukiman]]
## Related → [[brain-sense]], [[2026-05-20-brain-sense-naming-and-submission]], [[team-brain-merging]]
