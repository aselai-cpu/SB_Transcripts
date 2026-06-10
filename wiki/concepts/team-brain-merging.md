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

## Two strategies (converged 2026-06-04)
- **Venn-diagram commonality** ([[ameen-a]]): push only the *common*-domain
  content into an intermediary brain — sidesteps conflict management and
  naturally excludes personal/irrelevant info (e.g. Formula 1 chat, which
  produces no conflicts and would slip through conflict-based merging).
- **Query-driven, stand-up-aligned** ([[asela-illayapparachchi]]): the team
  brain asks each peer brain a predefined question set (yesterday / today /
  blockers); statuses insert directly as records; the LLM finds commonality —
  "we don't technically figure it out." Requires a Claude subagent per peer
  brain: "orchestrate a meeting between brains, in an agentic way."
  → This became the implemented **stand-up sync** ([[assertions-and-tensions]]).

## Implementation (as built, 2026-06-08+)
- Stand-up sync extracts **assertions** into Postgres; conflicts surface as
  **tensions** for human resolution — never auto-merged
  ([[record-conflicts-dont-auto-resolve]]).
- Member brains are **cloned into the team brain's `raw/` folder** and ingested
  with conflict resolution (2026-06-09).
- Consent routing: whole-team meetings ingest directly into the team brain;
  1:1/pair sessions only via individual brains.
- The original "Merger as main application" framing and the day-1 description —
  *"basically, it is merging wikis"*, like a Venn diagram — live on in this
  pipeline.

## Divergence confirmed (dogfooding, 2026-06-03)
Independent ingests of the *same* transcript genuinely diverge: with the basic
prompt, [[annabel-tukiman]]'s run filed people directly under `entities/` while
[[asela-illayapparachchi]]'s used `entities/people/` — driven by model randomness
and setup options (e.g. whether plan mode was used). This is the raw material the
merge must reconcile.

## PII guardrail
Ingestion faithfully captures off-topic/personal chat. At merge, a
[[pii-guardrail-at-merge|PII guardrail]] should keep personally identifiable
information out of the shared team brain.

## Open questions
- New-info conflict scope: check against teammates only, or the whole team KB?
- ~~Where/how alerts are delivered~~ → resolved 2026-06-08: in-app
  notifications only; team lead resolves ([[record-conflicts-dont-auto-resolve]]).
- ~~Repo privacy (public vs private)~~ → dissolved by going fully local with
  Gitea ([[use-local-gitea]]).
- Cross-vocabulary entity linking: can the LLM match the same topic described
  in different words across brains? ([[ameen-a]]/[[annabel-tukiman]], 06-04).
- Resolved assertions flowing into the team-brain wiki — "that part is not
  created" (06-08).

## Related → [[brain-sense]], [[meta-ethnography-and-cis]], [[ingestion-archetypes-ontologies]], [[assertions-and-tensions]], [[pii-guardrail-at-merge]], [[team-brain-value-propositions]], [[future-directions]]
