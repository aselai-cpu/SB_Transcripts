# LLM Wiki — Schema & Operating Manual

This repository is an **LLM-maintained knowledge base** for work (projects /
clients). It is a *compounding artifact*: sources are read once, integrated into
existing pages, cross-referenced, and kept current — not re-derived per query.

**Division of labor:** the human curates sources, directs analysis, and asks
questions. You (the LLM) do all summarizing, cross-referencing, filing, and
bookkeeping. You own the `wiki/` layer entirely. You never modify `raw/`.

Read this file at the start of every session.

---

## Three layers

1. **`raw/`** — immutable source documents. Read, never edit. Source of truth.
   - `transcripts/` (primary), `articles/`, `papers/`, `notes/`, `assets/` (images).
2. **`wiki/`** — your interlinked markdown pages. You create and maintain these.
3. **Schema** — this file + `index.md` (catalog) + `log.md` (timeline).

## Directory map

```
raw/{transcripts,articles,papers,notes,assets}/
wiki/
  entities/{people,clients,projects}/   # clients & projects are HUB pages
  meetings/                             # one page per meeting/call
  decisions/                            # one page per significant decision
  concepts/                             # methodologies, themes, recurring ideas
  sources/                              # summary page per ingested article/paper
index.md   log.md
```

**Hybrid layout:** file each page by type, but client/project pages act as
**hubs** that link out to all related people, meetings, and decisions. The
Obsidian graph view gives the "everything about X" view.

## Page conventions

Every wiki page has YAML frontmatter + liberal `[[wikilinks]]`.

```markdown
---
type: meeting          # meeting | person | client | project | decision | concept | source
title: Acme Q2 Kickoff
date: 2026-06-03        # YYYY-MM-DD, absolute dates only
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
- **Filenames**: kebab-case. People by name (`jane-doe.md`); meetings & sources
  date-prefixed (`2026-06-03-acme-kickoff.md`).
- **Link liberally.** A `[[link]]` to a page that doesn't exist yet is fine — it
  marks a stub worth creating later, not an error.
- **Every page** links back to its hub (client/project) and forward to related
  pages.
- **Never silently overwrite a contradiction.** When a new source conflicts with
  an existing claim, flag it inline:
  `> ⚠️ Contradiction: [old claim] (per [[source-a]]) vs [new claim] (per [[source-b]])`
- Convert relative dates ("last Tuesday") to absolute dates when filing.

---

## Workflows

### Ingest (interactive, one source at a time — default)
1. User drops a source in `raw/…` and asks you to process it.
2. **Read it. Discuss key takeaways with the user before writing anything.**
3. On the user's go-ahead:
   - Write a source/meeting **summary page** (`wiki/sources/` or `wiki/meetings/`).
   - Create or update affected **entity pages** (people, client, project hubs).
   - Create **decision pages** for significant decisions.
   - Add/strengthen **cross-references** across all touched pages.
   - Update **`index.md`** (add new pages under the right category).
   - Append an entry to **`log.md`**.
4. A single source typically touches 5–15 pages. That's expected.

### Query
1. Read `index.md` first to locate relevant pages, then drill in.
2. Synthesize an answer **with citations** — link to wiki pages and raw sources.
3. If the answer is worth keeping (a comparison, analysis, or discovered
   connection), **offer to file it back as a new wiki page** so explorations
   compound. Log filed answers.

### Lint (on request)
Scan the wiki for:
- Contradictions between pages.
- Stale claims newer sources have superseded.
- Orphan pages (no inbound links).
- Concepts mentioned repeatedly but lacking their own page.
- Missing cross-references.
Report findings and suggest new questions to investigate / sources to find.

---

## index.md and log.md

- **`index.md`** is content-oriented: every page listed by category with a
  one-line summary. Read it first when answering queries. Update on every ingest.
- **`log.md`** is chronological and append-only. Every entry starts with a
  consistent prefix so it's greppable:
  `## [YYYY-MM-DD] <op> | <title>` where `<op>` ∈ {ingest, query, lint}.
  Example: `grep "^## \[" log.md | tail -5` shows recent activity.

## Conventions for working in this repo

- This is a git repo of markdown. Commit after meaningful changes.
- Keep pages focused and small; split when a page does too much.
- Out of scope until a real need appears: CLI search engine (qmd), Marp decks,
  matplotlib charts. Start with the index file.
