---
type: decision
title: Zoom transcripts as the primary ingestion source (Obsidian as the tool)
date: 2026-05-19
status: decided
project: "[[brain-sense]]"
source: "[[2026-05-19-brain-sense-ideation]]"
---

# Decision: Zoom transcripts first; opinionated about Obsidian

**Decision.** Start ingestion with **Zoom meeting transcripts** (plus web pages
via Obsidian Clipper); emails, Slack/company chat, and Teams are later
connectors. Be **opinionated about Obsidian** as the wiki tool.

**Why.** Keep the POC simple (Ameen: "keep it simple with Zoom… refining can
be done with other connectors"). Meetings are where most team knowledge — and
most tacit knowledge — surfaces; production-bug resolution mostly happens over
long Zoom calls, so transcripts even cover Annabel's "learning loop" use case.

**How.** First job: ingest the 2026-05-19 meeting's own transcript into each
member's brain, then sync to the team brain (happy path first). Later refined
by the consent rule (whole-team meetings ingest directly into the team brain;
1:1s via individual brains — [[2026-06-04-brain-sense-merging-strategies]])
and Whisper voice logging as a developer-friendly capture path
([[2026-06-09-brain-sense-morning-sync]]).

## Related → [[brain-sense]], [[tacit-knowledge]], [[team-brain-merging]]
