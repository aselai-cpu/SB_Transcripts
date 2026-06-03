# Log

Chronological, append-only record of wiki activity. Each entry starts with
`## [YYYY-MM-DD] <op> | <title>` (op ∈ ingest, query, lint) for greppability:
`grep "^## \[" log.md | tail -5`.

## [2026-06-03] bootstrap | Wiki initialized
Created directory structure, `CLAUDE.md` schema, seed `index.md` and `log.md`.
Domain: work / projects / clients. Primary source: meeting/call transcripts.
Ready for first ingest.

## [2026-06-03] ingest | Brain Sense Design Discussion (2026-06-02 transcript)
Source: `raw/transcripts/GMT20260602-063032_Recording.transcript.vtt`.
Created 14 pages: 1 meeting, 1 project hub ([[brain-sense]]), 1 client hub
([[apec-ai-hackathon]]), 3 people, 4 decisions, 4 concepts (incl.
[[future-directions]]). Updated `index.md`. No contradictions (first source).
Open questions noted on [[team-brain-merging]] and the meeting page.

## [2026-06-03] ingest | Brain Sense Ontology Deep-Dive (2026-06-03 transcript)
Source: `raw/transcripts/GMT20260603-022727_Recording.transcript.vtt`.
Created 7 pages: 1 meeting ([[2026-06-03-brain-sense-ontology-deep-dive]]),
4 concepts ([[tacit-knowledge]], [[code-as-ground-truth]],
[[team-brain-value-propositions]], [[team-psychology-and-intersubjectivity]]),
2 decisions ([[adopt-ontology-based-ingestion]], [[pii-guardrail-at-merge]]).
Updated [[brain-sense]] (3-component architecture, Planner, peers/, sync/privacy),
[[ingestion-archetypes-ontologies]] (CQs, classes, tacitness metrics), 
[[team-brain-merging]] (divergence confirmed + PII), [[future-directions]], and
all 3 people pages. Updated `index.md`.
⚠️ Flagged 1 contradiction: Asela's leave start (11 June vs 4th) on his page.
