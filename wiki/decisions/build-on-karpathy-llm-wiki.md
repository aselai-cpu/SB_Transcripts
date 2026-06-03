---
type: decision
title: Build on Karpathy's LLM-wiki pattern
date: 2026-06-02
status: decided
project: "[[brain-sense]]"
source: "[[2026-06-02-brain-sense-design-discussion]]"
---

# Decision: Build on Karpathy's LLM-wiki pattern

**Decision.** [[brain-sense]] adopts the Karpathy LLM-wiki / second-brain pattern
as its foundation — three operations (**ingest, query, lint**) over a git repo of
markdown maintained by Claude Code, browsed in Obsidian.

**Why.** It's a proven, simple base the team can stand up immediately and
dogfood; the project's novelty layers on top of it (merging), not under it.

**How.** Create a brain via the Karpathy prompt (Google "LLM wiki", first
result) in Claude Code plan mode. Setup picks: brain type (e.g. *work team
knowledge*), Obsidian = yes, ingest types (wiki/web, PDF, transcript, image),
search (defer/drift search now; QMD later for scale), outputs (index, comparison
tables, Marp). Resulting structure: `CLAUDE.md`, `index.md`, `log.md`, raw/ +
wiki/ (sources, entities, concepts, outputs).

## Related → [[second-brain-vs-rag]], [[ingestion-archetypes-ontologies]], [[core-novelty-brain-merging]]
