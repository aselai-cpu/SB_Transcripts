---
type: decision
title: Add a PII guardrail at merge time
date: 2026-06-03
status: proposed
project: "[[brain-sense]]"
source: "[[2026-06-03-brain-sense-ontology-deep-dive]]"
---

# Decision: PII guardrail at merge

**Decision (proposed).** When merging individual brains into the team brain,
apply a **guardrail that excludes personally identifiable information** from the
central wiki.

**Why.** Ingestion faithfully captures off-topic chat (the meeting opened with
religion/nationality). Useful as context in a *personal* brain, but such PII
should not flow into a shared/central team brain — especially given Singapore
public-sector sensitivity (raised by [[annabel-tukiman]]).

**How.** A merge-time filter classifies content; PII is dropped or quarantined
before it reaches the team brain. Interacts with the broader privacy question
(public vs private repos) tracked on [[brain-sense]].

## Related → [[team-brain-merging]], [[brain-sense]]
