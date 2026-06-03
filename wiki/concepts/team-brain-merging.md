---
type: concept
title: Team Brain Merging
tags: [second-brain, merging, core-concept]
source: "[[2026-06-02-brain-sense-design-discussion]]"
---

# Team Brain Merging

The central, novel mechanism of [[brain-sense]] ([[core-novelty-brain-merging]]).

## The idea
Each member keeps an individual second brain (a git repo). Members ingest the
same sources (e.g. a Zoom transcript) **independently**, producing **divergent
wikis** due to model randomness and different
[[ingestion-archetypes-ontologies|archetypes/ontologies]]. A central **Merger**
reconciles the individual wikis into a shared **team brain**.

## Merge logic
- **Aligned** ideas → safely merge / update the team wiki.
- **Contradicting** ideas → postpone the merge (PR-like), broadcast a conflict
  notification (e.g. an email) for the team to resolve.
- **Lone dissenter still alerts** — never just take the majority; the single
  differing voice (e.g. the security expert) may be the correct one.
- **Hierarchy** is possible: e.g. a security architect can force-push their wiki
  to the team brain; affected members are then notified their personal brain now
  contradicts the team brain.

## Mechanics (reciprocal translation)
At merge time, when A has a page B lacks, **query B's brain with A's question**
(and vice versa) to test agreement, then synthesize. Grounded in
[[meta-ethnography-and-cis]]. To be implemented as Claude **skills** (e.g. a
reciprocal-comparison / CIS skill).

## Implementation notes
- The **Merger** is "the main application": scheduled or triggered, reads the
  member repos, identifies misalignments, raises notifications.
- A fundamental description voiced: *"basically, it is merging wikis"* — like a
  Venn diagram, focus on what differs.

## Open questions
- New-info conflict scope: check against teammates only, or the whole team KB?
- Where/how alerts are delivered.

## Related → [[brain-sense]], [[meta-ethnography-and-cis]], [[ingestion-archetypes-ontologies]], [[future-directions]]
