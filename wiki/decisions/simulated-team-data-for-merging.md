---
type: decision
title: Generate simulated team data to test merging
date: 2026-06-04
status: done
project: "[[brain-sense]]"
source: "[[2026-06-04-brain-sense-merging-strategies]]"
---

# Decision: Simulated 30-day team data for merge testing

**Decision.** Use AI to generate a **fictional team** (PO, PM, scrum master,
tech lead, 2 senior + 3 junior devs) working ~30 days on a project, producing
day-wise fictional transcripts to build enriched individual brains — so merge
R&D isn't blocked waiting for real dogfooding data.

**Why.** Proposed by [[ameen-a]], endorsed by all: real dogfooding data
accumulates too slowly (neither Ameen nor Annabel had used their brains yet as
of 06-04), and the Round 1 deadline is 12 June. Supplements — does not replace —
[[dogfood-individual-brains-then-merge]].

**How.** Seed scenarios from real problems (Reddit/forums); inject noise
(coffee chat, an "Arsenal football game") to mimic dirty real data; generate
with **Haiku** (cost guardrail — TW Claude sub ≈ $100/person/month), Sonnet
only for the final dataset. MiroFish considered for event simulation.

**Status.** Done — Ameen produced synthetic JSON transcripts used in the
Playwright conflict-detection scenarios (Bob/Alice) by
[[2026-06-08-brain-sense-prototype-walkthrough]].

## Related → [[brain-sense]], [[team-brain-merging]], [[assertions-and-tensions]]
