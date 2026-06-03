---
type: meeting
title: Brain Sense Design Discussion
date: 2026-06-02
client: "[[apec-ai-hackathon]]"
project: "[[brain-sense]]"
tags: [hackathon, design, second-brain, kickoff]
participants: ["[[asela-illayapparachchi]]", "[[ameen-a]]", "[[annabel-tukiman]]"]
sources: ["[[raw/transcripts/GMT20260602-063032_Recording.transcript.vtt]]"]
duration: ~2h
---

## Summary
First substantial design discussion for the [[brain-sense]] hackathon project: a
team of three designing their own LLM second-brain product. Covered the core
concept (second brain vs RAG), the novel contribution (merging individual brains
into a team brain), the theoretical grounding (meta-ethnography / CIS), cloud
and tooling decisions, and a dogfooding plan. Included a live demo of creating a
second brain in Claude Code and ingesting a YouTube transcript.

## Key points
- Build on Karpathy's LLM-wiki idea: three operations — **ingest, query, lint**.
  See [[second-brain-vs-rag]].
- Second brain *synthesizes* knowledge at ingest (LLM at both ingest and query —
  "dual pass"); RAG only retrieves raw chunks at query. RAG is effectively a
  subset of the second brain. Trade-off: second brain can hallucinate more.
- Two ingest strategies: Karpathy-style **summarization** vs **ontology-based
  extraction**. See [[ingestion-archetypes-ontologies]].
- The differentiator is **merging individual brains into a team brain** — see
  [[team-brain-merging]], grounded in [[meta-ethnography-and-cis]].
- Live demo: created a "work team knowledge" brain in Claude Code (plan mode),
  ingested an Obsidian second-brain YouTube transcript → 16 pages (1 source,
  9 entities, 6 concepts). Structure: `CLAUDE.md`, `index.md`, `log.md`,
  `README`, raw/ + wiki/ (sources, entities, concepts, outputs).

## Decisions
- [[build-on-karpathy-llm-wiki]]
- [[core-novelty-brain-merging]]
- [[start-with-gcp]]
- [[dogfood-individual-brains-then-merge]]

## Logistics
- APEC hackathon Round 1 = **video demo**, due ~June 11–12 (Pacific). Top 5 teams
  per region advance. See [[apec-ai-hackathon]].
- 66 projects seen in the list; everyone from Singapore shares one mentor.
- [[asela-illayapparachchi]] & [[annabel-tukiman]] on leave from 11 June but
  available; next meeting **2026-06-03 10:30** (~1h) + an evening session.

## Open questions
- Conflict-check scope on new info: against teammates only, or the whole team KB?
- How are merge alerts delivered (website / Merger app / email)?
- Is Obsidian needed long-term, or can it stay terminal-only?

## Action items
- **[[asela-illayapparachchi]]**: share the recording/transcript; prototype a
  reciprocal-comparison / CIS Claude skill; check GCP.
- **[[annabel-tukiman]]**: request GCP via NEO, create a 3-person team (Asela as
  contact email); continue Anthropic agent-skills course.
- **[[ameen-a]]**: create his second brain & ingest this transcript; continue
  Anthropic Claude API course (module 2).
- **All**: independently ingest this transcript + second-brain learnings before
  next session, ready for a local merge test.

## People → [[asela-illayapparachchi]], [[ameen-a]], [[annabel-tukiman]]
## Related → [[brain-sense]], [[apec-ai-hackathon]], [[future-directions]]
