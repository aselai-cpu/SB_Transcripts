---
type: decision
title: Record conflicts as tensions; humans resolve, never auto-merge
date: 2026-06-08
status: decided
project: "[[brain-sense]]"
source: "[[2026-06-08-brain-sense-prototype-walkthrough]]"
---

# Decision: Record conflicts, don't auto-resolve

**Decision.** The merger **records every assertion and flags conflicts
("tensions") without resolving them**. Disagreements are never silently merged
into one belief; a human resolves each tension. "It doesn't resolve, it just
records everything" (Asela).

**Why.** Conflict handling *is* the product — "the biggest point in the team
brain is how the conflicts are getting handled." Silently picking a side would
destroy exactly the signal ([[knowledge-drift]]) the system exists to surface.
Consistent with the day-1 "lone dissenter still alerts" principle
([[team-brain-merging]]).

**How.**
- Assertions extracted from stand-up answers; conflicts reference assertion IDs
  ([[assertions-and-tensions]]).
- Notifications **in the web app only** (no GChat integration for the demo).
- The **team lead** (whoever created the team brain) resolves team-brain
  conflicts; individuals whose assertions conflict are notified.
- Target design: a resolution record = conflicting assertion IDs + explanation
  (e.g. "miscommunication in 85"); resolved content then flows into the
  team-brain wiki (not yet built as of 06-08).
- Pitch framing: claims classified **supported / contradicted / not covered**.

## Related → [[team-brain-merging]], [[assertions-and-tensions]], [[knowledge-drift]], [[brain-sense]]
