---
type: decision
title: PII guardrail — keep PII out of the shared team brain
date: 2026-06-03
status: in-progress
project: "[[brain-sense]]"
source: "[[2026-06-03-brain-sense-ontology-deep-dive]]"
---

# Decision: PII guardrail

**Decision.** Personally identifiable information never enters the shared team
brain. Originally framed as a merge-time filter; by 2026-06-09 the mechanism
moved earlier — **at ingestion/commit time on individual brains** too.

**Why.** Ingestion faithfully captures off-topic chat (e.g. "your name is
Asela, I'm from Sri Lanka"). Useful as context in a *personal* brain, but PII
must not flow into a shared brain — Singapore public-sector sensitivity
(raised by [[annabel-tukiman]]; privacy flagged from day 1 on
[[2026-05-19-brain-sense-ideation]], where Ameen proposed the PR-consent
workflow: every conversation participant must approve promotion).

**How (concretized over time).**
- 2026-06-04: **redaction at merge** (local retention optional); an
  expose/deny **manifest**; pre-merge privacy review as a Claude **hook**;
  candidate GDPR/HIPAA/repo-scanning tool integration
  ([[2026-06-04-brain-sense-merging-strategies]]).
- 2026-06-09: **GitLeaks / TruffleHog-style tools as Claude pre-commit hooks**
  using AI to detect PII before content is committed to git —
  [[ameen-a]] researching ([[2026-06-09-brain-sense-pitch-review]]).
- 2026-06-10 — **as built** (supersedes the GitLeaks/TruffleHog plan):
  [[ameen-a]] implemented **deterministic regex scrubbing** (emails, phones,
  credit cards, IPs) at three pipeline hooks — before the Anthropic API,
  before DB save, before publishing. Known gap: semantic PII (personal names)
  passes through — accepted POC limitation. Approved & pushed
  ([[2026-06-10-brain-sense-video-planning]]).
- Related consent rule: whole-team meetings ingest directly into the team
  brain; 1:1/pair sessions only via individual brains.

## Related → [[team-brain-merging]], [[brain-hierarchy]], [[brain-sense]]
