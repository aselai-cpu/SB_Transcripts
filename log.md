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

## [2026-06-03] lint | Health check (22 pages)
No orphans (every page ≥2 inbound links); no broken wikilinks. Findings:
(1) raw/ source links lack `.vtt` ext → won't resolve in Obsidian;
(2) Asela leave-date contradiction still open;
(3) [[future-directions]] duplicates [[team-psychology-and-intersubjectivity]] +
the Planner section on [[brain-sense]] — trim to pointers;
(4) [[apec-ai-hackathon]] deadline phrasing "~11–12" → tighten to 12 June.
Gaps: no page yet for Brain Sense Planner / Merger / Code analyzer; research
papers not ingested here; open questions (conflict scope, alert delivery,
repo privacy). Awaiting user go-ahead on fixes.

## [2026-06-03] lint-fix | Applied lint fixes
(1) Added `.vtt` to both raw source links (resolve in Obsidian).
(2) Resolved leave-date contradiction → Asela on leave from 4 June (confirmed).
(3) Trimmed [[future-directions]] duplicates to pointers.
(4) Tightened deadline to 12 June on [[apec-ai-hackathon]] + [[brain-sense]].
New: created [[brain-sense-planner]] stub; wired into hub, Asela, future-directions, index.
Re-checked: no orphans, no broken wikilinks.
