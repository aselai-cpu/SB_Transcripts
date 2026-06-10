---
type: concept
title: Assertions & Tensions (stand-up sync conflict model)
tags: [merging, data-model, implementation]
source: "[[2026-06-08-brain-sense-prototype-walkthrough]]"
---

# Assertions & Tensions

The implemented conflict-detection data model in the [[brain-sense]] prototype —
the concrete realization of [[team-brain-merging]]'s query-driven strategy.

## Pipeline
1. **Stand-up sync** — the team brain asks each peer brain a predefined
   question set (what did you do yesterday / today / blockers; candidate
   fourth: "what are your learnings today?"). Runs daily; individual Q&A also
   ingests back into the individual brain and syncs periodically.
2. **Assertion extraction** — answers are decomposed into atomic **assertions**
   stored in Postgres (sync ID, member ID, answer ID, text) at the
   team-brain-database level, *not* in the brain repos.
3. **Tension detection** — conflicting assertions are flagged as a conflict
   referencing the assertion IDs. Works both within one person's claims
   (observed: Bob's assertion 85 "source already ingested" vs 87 "no sources
   ingested") and across people (Bob vs Alice scenarios).
4. **Resolution** — human-only, per [[record-conflicts-dont-auto-resolve]]:
   notification in the web app → team lead resolves → resolution record
   (assertion IDs + explanation). Resolved content should then enter the
   team-brain wiki (gap as of 06-08: "that part is not created").

## Lineage
Descends from the **claim verification** idea ([[code-as-ground-truth]],
Claimify-style atomic claims) and the stand-up-aligned merge strategy from
[[2026-06-04-brain-sense-merging-strategies]]. Pitch vocabulary: claims are
**supported / contradicted / not covered** ([[knowledge-drift]]).

## Test harness
Playwright E2E scenarios drive multi-day syncs over the synthetic 30-day
transcripts ([[simulated-team-data-for-merging]]) and record WebM demo videos.

## Related → [[team-brain-merging]], [[record-conflicts-dont-auto-resolve]], [[knowledge-drift]], [[brain-sense]]
