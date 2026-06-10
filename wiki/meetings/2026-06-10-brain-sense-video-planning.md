---
type: meeting
title: Brain Sense — Demo Video Planning & PII Demo
date: 2026-06-10
client: "[[apec-ai-hackathon]]"
tags: [video, pii, demo, dogfooding]
sources: ["[[raw/transcripts/GMT20260610-022818_Recording.transcript.vtt]]"]
duration: ~1h 43m
attendees: ["[[asela-illayapparachchi]]", "[[annabel-tukiman]]", "[[ameen-a]]"]
---

# 2026-06-10 — Demo Video Planning & PII Demo

Two days before the deadline: the team converged on the **5-minute video
structure**, approved Ameen's **PII scrubbing implementation**, and — in a
dogfooding move — ended the meeting early to **ingest its own transcript** and
have the second brain generate the video plan. (Ameen joined ~29 min late;
Asela had scheduled the invite in the wrong timezone.)

## Summary
Annabel reported team-brain UI progress (separate **card** for Team/Code Brain
querying, not a drop-down — approved) and sync-test feedback (5 members × 5
days of the synthetic transcripts; output too long, needs condensing; she'll
add a people-involved column to assertions). Ameen demoed PII protection:
**deterministic regex scrubbing hooks** at three pipeline points. Asela walked
through Playwright conflict scenarios, the deck condensed from 43 to **15
slides (`pitch.html`)**, and a minute-by-minute video storyboard.

## Key points
- **PII as built** ([[pii-guardrail-at-merge]]): regex scrubbing (emails,
  phones, credit cards, IPs) before the Anthropic API, before DB save, and
  before publishing — "DB stays clean, the UI stays clean, the published
  report stays clean." Known gap: semantic PII (names — "Sarah called about
  her contract") passes through; accepted as a POC limitation. ⚠️ Supersedes
  the GitLeaks/TruffleHog plan from [[2026-06-09-brain-sense-pitch-review]].
- **Conflict taxonomy** (Asela): member-vs-member → schedule a discussion or
  suggest a fix; team-vs-individual → alignment conversation; team-vs-code →
  "the team has a drifted understanding about the code" ([[knowledge-drift]]).
  Resolution meetings produce transcripts that, re-ingested, close the loop.
  Also pitched as a sprint-retrospective aid.
- **Video structure**: ≤1 min problem statement (Ameen: "if we explain it for
  more than a minute… we don't have a very clear statement"), 2–3 min demo —
  wizard creates the three brains (~20s) → clone → **Obsidian** second brain
  (~20–30s; Asela insisted: "the de facto UI for the second brain", over
  Ameen's diagram-only preference) → commit → scheduled sync detects conflicts
  → resolution in the UI → cross-brain querying (Annabel's reminder) →
  differentiation (Glean / wiki / Stack Overflow) → future vision.
- **Submission logistics**: the form expects a **Zoom video URL** (record on
  Zoom, can't edit); repo must be a **Neo (company) repo** — Matt corrected
  Truong's earlier personal-repo guidance.
- **Bugs found** (Asela's Playwright runs): stray "GPT" labels, localhost
  references, and Playwright overwrote the default stand-up questions —
  revert needed.
- **Dogfood-the-planning** (Ameen's idea, all agreed): end the meeting,
  ingest the transcript, ask the brain for the video structure. Asela's brain
  ingested up to transcript "6263"; only Asela can download Zoom transcripts,
  so he shares them (or the ingested brain).
- **Schedule slip**: Wednesday was meant for *recording* the video
  ([[2026-06-09-brain-sense-pitch-review]]); it went to *planning* it —
  buffer now compressed against Annabel's 06-11 flight and the 06-12 deadline.
- **Mentor call 3 PM same day** (mentor apparently named Kim); each member to
  individually rehearse a 5-minute Zoom presentation.
- Misc: Asela used the just-released Anthropic **Fable** model (~2× faster
  than Opus, in Claude Max until June 22); Ameen cited the launch article
  (Stripe 15M-line refactor pilot; "Mythos" security model). Ameen has a job
  interview 2026-06-11.

## Decisions
- Team/Code Brain queries get separate UI **cards** (Annabel; approved).
- **Regex PII scrubbing approved and pushed** (names gap accepted for POC).
- Video: Zoom-recorded, ≤1 min problem + 2–3 min demo with pre-run projects
  showing conflicts; Obsidian shown briefly; "progress so far" slide rebranded
  as "shown in the demo" + future.
- **Use Neo repos** for submission.
- Dogfood the video planning through the second brain.

## Action items (as of this meeting)
- Ameen: push PII scrubbing (done in-meeting); interview 06-11.
- Annabel: people-involved column on assertions; Team/Code Brain cards.
- Asela: fix GPT/localhost/stand-up-question regressions; download & share all
  Zoom transcripts; ingest today's and extract the video structure.
- All: mentor call 3 PM 06-10; rehearse 5-min presentations; record and submit
  by 2026-06-12 22:59 PT.

## People → [[asela-illayapparachchi]], [[ameen-a]], [[annabel-tukiman]]
## Related → [[brain-sense]], [[2026-06-09-brain-sense-pitch-review]], [[pii-guardrail-at-merge]], [[knowledge-drift]]
