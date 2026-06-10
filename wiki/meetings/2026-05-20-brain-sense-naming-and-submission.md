---
type: meeting
title: Brain Sense Naming & Hackathon Submission Draft
date: 2026-05-20
client: "[[apec-ai-hackathon]]"
tags: [naming, submission, prototype-demo, theory]
sources: ["[[raw/transcripts/GMT20260520-070818_Recording.transcript.vtt]]"]
duration: ~1h 16m
attendees: ["[[asela-illayapparachchi]]", "[[ameen-a]]", "[[annabel-tukiman]]"]
---

# 2026-05-20 — Naming & Submission Draft

The meeting where the project was **named "Brain Sense"** (proposed by Ameen,
riffing on "AI sense"; Asela endorsed — "sense-making") and the team name
**"Three A's"** was picked (Annabel). The team drafted the hackathon submission
description with Claude (~200 words, "like an abstract for a research paper" per
Ameen) and deferred final submission to 2026-05-21.

## Summary
Asela demoed a prototype second brain he'd built (ingesting a social
neuroscience lecture series, an Obsidian second-brain research paper, and
social-science methodology material), with command verbs **ingest / query /
promote / inherit / sync-check** (pre-Karpathy-adoption vocabulary) and an
Excalidraw vision diagram. He explained the theoretical grounding
([[meta-ethnography-and-cis]], intersubjectivity) and the brain-hierarchy
architecture ([[brain-hierarchy]]). The team scoped the POC to a single team
([[scope-poc-single-team]]), filled the submission form (3 people, Python,
Claude-generated description), and sorted Claude-access and GitHub-repo
logistics.

## Key points
- **[[brain-hierarchy]]** (Asela): private main brain (with a "soul" of
  principles/ethics) → manifest-filtered project/"shadow" brains → synthesized
  team brain → department/org brains. Project brains are contextual, evolve
  independently, support parallel projects (e.g. CSIT), and promote learnings
  back to the main brain.
- **Merging methodology**: meta-ethnography + critical interpretative synthesis
  as the procedural framework; "team dynamics is social science, not natural
  science." Ameen's Venn-diagram framing — merging = finding the intersection —
  endorsed: "that should be what our harness should be doing."
- **Anti-goals** (from the generated vision doc): not a note-taking app, not
  RAG, not enterprise search (vs Glean — "we are doing synthesizing"), not
  surveillance, not productivity, not codegen. On Annabel's RAG challenge:
  synthesis is **agentic pre-synthesization** done ahead of prompt time
  ([[second-brain-vs-rag]]).
- **Code-brain integration idea**: a code wiki validates that team ideas match
  implementation, pushing flags on conflict ([[code-as-ground-truth]]).
- **Privacy deferred**: PII redaction mentioned; Asela: "let me come back on
  that" → later [[pii-guardrail-at-merge]].
- **Claude access**: Asela's TW learning-grant renewal denied (monthly cap
  ~$80–100, uses private subscription); Ameen got the grant twice; referral
  invites available as fallback.
- Asela pushed the prototype repo to GitHub (private), invited both teammates;
  `.claude` skills dir was missing and to be pushed.
- Side context: Ameen waiting on security clearance (submitted 2026-03-30);
  Annabel approached for an "HDX video sense" project. Asela bought a Whisper
  Flow trial for speech-to-text.

## Decisions
- **Project name = Brain Sense; team name = Three A's.**
- **[[scope-poc-single-team]]** — single-team POC; org/department merging stays
  hypothetical.
- First build targets: personal second brain + team brain; use Claude as much
  as possible; Python on the form.
- Defer submission one day (meet 2026-05-21, ~30 min, finalize & submit).

## People → [[asela-illayapparachchi]], [[ameen-a]], [[annabel-tukiman]]
## Related → [[2026-05-19-brain-sense-ideation]], [[brain-sense]], [[brain-hierarchy]], [[meta-ethnography-and-cis]]
