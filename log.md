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

## [2026-06-10] ingest | Batch: 6 transcripts (2026-05-19 → 2026-06-09)
Sources: `GMT20260519-095452`, `GMT20260520-070818`, `GMT20260604-070058`,
`GMT20260608-022955 (1)`, `GMT20260609-022759`, `GMT20260609-070157` (.vtt).
Read via 6 parallel agents, integrated in one pass.
**New (15 pages):** 6 meetings ([[2026-05-19-brain-sense-ideation]],
[[2026-05-20-brain-sense-naming-and-submission]],
[[2026-06-04-brain-sense-merging-strategies]],
[[2026-06-08-brain-sense-prototype-walkthrough]],
[[2026-06-09-brain-sense-morning-sync]],
[[2026-06-09-brain-sense-pitch-review]]); 6 decisions
([[zoom-transcripts-primary-source]], [[scope-poc-single-team]],
[[simulated-team-data-for-merging]], [[use-local-gitea]],
[[record-conflicts-dont-auto-resolve]], [[brain-templates-two-flavors]]);
3 concepts ([[brain-hierarchy]], [[assertions-and-tensions]],
[[knowledge-drift]]).
**Updated (14):** [[brain-sense]] (3-brain architecture, stack, deadline),
[[brain-sense-planner]] (built; evolution log), [[apec-ai-hackathon]]
(deadline 06-12 22:59 PT, 5-min demo format, mentor), all 3 people pages,
[[team-brain-merging]], [[second-brain-vs-rag]], [[future-directions]],
[[code-as-ground-truth]], [[meta-ethnography-and-cis]],
[[pii-guardrail-at-merge]], [[adopt-ontology-based-ingestion]] (⚠️ softened to
flavor choice), [[start-with-gcp]] (⚠️ superseded for Round 1),
[[core-novelty-brain-merging]] (provenance → 05-19),
[[dogfood-individual-brains-then-merge]]. Updated `index.md`.
Notable: origin meetings predate prior ingests — provenance corrected, no
contradictions; Asela works through his leave (nuance recorded); demo format
"no slides" supersedes earlier assumptions.

## [2026-06-10] ingest | Brain Sense video planning (2026-06-10 transcript)
Source: `raw/transcripts/GMT20260610-022818_Recording.transcript.vtt` (appeared
mid-batch; ingested same day). Created
[[2026-06-10-brain-sense-video-planning]]. Updated [[pii-guardrail-at-merge]]
(⚠️ as-built = regex scrubbing hooks, supersedes the GitLeaks/TruffleHog plan),
[[brain-sense]] (video slipped to planning; Neo repo + Zoom-URL submission),
[[apec-ai-hackathon]] (organizers Matt/Truong; mentor "Kim"), all 3 people
pages (action items as of 06-10), `index.md`.

## [2026-06-10] query | 5-minute Round 1 presentation plan → filed
Question: "plan a 5-minute presentation based on the conversations."
Synthesized from [[2026-06-10-brain-sense-video-planning]] (storyboard),
[[2026-06-09-brain-sense-pitch-review]] (deck content), [[apec-ai-hackathon]]
(format constraints). Filed as [[round1-presentation-plan]]: ≤1 min problem
(knowledge drift / cognitive debt) → 2.5 min demo (wizard → Obsidian →
stand-up sync → conflict resolution → cross-brain query) → judge-proofing
(differentiation, implicit hallucination answer, PII) → future vision + close.
Linked from [[brain-sense]] hub and `index.md`.
