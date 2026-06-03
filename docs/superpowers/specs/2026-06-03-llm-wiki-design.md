# LLM Wiki / Second Brain — Design

**Date:** 2026-06-03
**Status:** Approved

## Purpose

A persistent, interlinked markdown knowledge base for work (projects/clients),
maintained by the LLM and browsed in Obsidian. Unlike RAG, the wiki is a
**compounding artifact**: sources are read once, integrated into existing pages,
cross-referenced, and kept current — not re-derived on every query.

The human curates sources, directs analysis, and asks questions. The LLM does
all summarizing, cross-referencing, filing, and bookkeeping.

## Sources

Primary: **meeting/call transcripts**. Also: web articles/clips, papers/PDFs,
personal/work notes.

## Domain

**Work / projects / clients** (consulting-style). Core entity types:
people, clients/orgs, projects, meetings, decisions, concepts.

## Tooling

Obsidian (browsing + graph view) alongside this LLM agent (editing). Conventions
are Obsidian-native: `[[wikilinks]]`, YAML frontmatter (Dataview-compatible).
The wiki is a git repo of markdown. Search starts with `index.md`; a CLI search
engine (e.g. qmd) can be added later if the wiki grows large.

## Ingest style

Interactive, one source at a time. The LLM reads, discusses takeaways, then
writes/updates pages with user guidance.

## Architecture — chosen approach: Hybrid (C)

Page-type folders (unambiguous filing) + client/project **hub pages** that link
to all related people, meetings, and decisions. The graph view ties everything
together, giving an "everything about X" view without nesting.

### Directory structure

```
BasicForTranscripts/
├── CLAUDE.md              # the schema — how the wiki works (read every session)
├── index.md               # content catalog: every page, one-line summary, by category
├── log.md                 # chronological append-only record of ingests/queries/lints
├── raw/                   # immutable source documents (read, never edited)
│   ├── transcripts/
│   ├── articles/
│   ├── papers/
│   ├── notes/
│   └── assets/            # downloaded images
└── wiki/                  # LLM-owned, interlinked markdown
    ├── entities/
    │   ├── people/        # one page per person
    │   ├── clients/       # client/org hub pages
    │   └── projects/      # project hub pages
    ├── meetings/          # one page per meeting/call (links to source transcript)
    ├── decisions/         # one page per significant decision
    ├── concepts/          # methodologies, themes, recurring ideas
    └── sources/           # summary page per ingested source (articles, papers)
```

## Page conventions

Every wiki page has YAML frontmatter + liberal `[[wikilinks]]`.

Example (meeting page):

```markdown
---
type: meeting          # meeting | person | client | project | decision | concept | source
title: Acme Q2 Kickoff
date: 2026-06-03
client: "[[Acme]]"
tags: [kickoff, planning]
sources: ["[[raw/transcripts/2026-06-03-acme-kickoff]]"]
---

## Summary
## Key points
## Decisions → [[decision-acme-scope]]
## People → [[Jane Doe]], [[John Smith]]
## Related → [[Acme Q1 Review]]
```

Rules:
- **Filenames**: kebab-case. People by name (`jane-doe.md`); meetings
  date-prefixed (`2026-06-03-acme-kickoff.md`).
- **Linking**: liberal `[[wikilinks]]`; links to not-yet-created pages are fine
  (they mark stubs to fill later).
- **Every page** links back to its hub (client/project) and forward to related
  pages.
- **Contradictions**: when a new source conflicts with an existing claim, flag
  inline with `> ⚠️ Contradiction:` rather than silently overwriting.

## Workflows (encoded in CLAUDE.md)

### Ingest (interactive, one at a time)
1. User drops a source in `raw/…` and asks to process it.
2. LLM reads it, **discusses key takeaways** with the user before writing.
3. On go-ahead: write source/meeting summary page → create/update affected
   entity pages (people, client, project) → log decisions → add/strengthen
   cross-references → update `index.md` → append to `log.md`.
4. One source typically touches 5–15 pages.

### Query
1. Read `index.md` to find relevant pages, drill in, synthesize an answer
   **with citations** (links to wiki pages + raw sources).
2. If the answer is worth keeping (comparison, analysis, discovered connection),
   offer to **file it back as a new wiki page** so explorations compound.

### Lint (on request)
Scan for: contradictions between pages, stale claims superseded by newer
sources, orphan pages (no inbound links), concepts mentioned but lacking a page,
missing cross-references. Report findings + suggest new questions/sources.

### Log format
Consistent prefix for greppability:
`## [2026-06-03] ingest | Acme Q2 Kickoff`
→ `grep "^## \[" log.md | tail -5`

## Build scope (initial scaffold)

1. `git init` (the wiki is a git repo of markdown).
2. Create the directory tree above (with `.gitkeep` in empty dirs).
3. Write `CLAUDE.md` encoding structure + conventions + workflows.
4. Seed `index.md` (empty catalog with category headers) and `log.md` (with a
   bootstrap entry).
5. Commit.

## Out of scope (YAGNI for now)

- CLI search engine (qmd) — add only if/when the index file stops scaling.
- Marp slide decks, matplotlib charts — add when a query actually calls for it.
- Image-heavy handling beyond the `raw/assets/` folder convention.
