# Log

Chronological, append-only record of wiki activity. Each entry starts with
`## [YYYY-MM-DD] <op> | <title>` (op ∈ ingest, query, lint) for greppability:
`grep "^## \[" log.md | tail -5`.

## [2026-06-03] bootstrap | Wiki initialized
Created directory structure, `CLAUDE.md` schema, seed `index.md` and `log.md`.
Domain: work / projects / clients. Primary source: meeting/call transcripts.
Ready for first ingest.
