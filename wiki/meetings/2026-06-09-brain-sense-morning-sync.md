---
type: meeting
title: Brain Sense — Morning Sync (brain templates, connected brains, pitch narrative)
date: 2026-06-09
client: "[[apec-ai-hackathon]]"
tags: [templates, wizard, pitch, dogfooding]
sources: ["[[raw/transcripts/GMT20260609-022759_Recording.transcript.vtt]]"]
duration: ~41 min
attendees: ["[[annabel-tukiman]]", "[[asela-illayapparachchi]]", "[[ameen-a]]"]
---

# 2026-06-09 (morning) — Brain Templates & Connected Brains

Morning standup three days before Round 1 submission. Asela presented the **six
brain template repositories** he built on 2026-06-08 — three brain types
(individual / team / code) × two flavors (summarization / ontology) —
([[brain-templates-two-flavors]]) and laid out the **connected-brain wiring**.
The second half shaped the pitch around **understanding–code drift**
([[knowledge-drift]]).

## Summary
Ameen had the codebase running via **Colima** (Claude Code + Superpowers did
the setup) and demoed the Planner wizard creating a project ("Team Green
Ripple") with auto-provisioned local repos, live-debugging a 404/Gitea-login
issue with Asela. Annabel was still setting up. Asela explained that the wizard
should instantiate brains from the templates (plus a bootstrap interview
script), the user picks ontology vs summarization at team creation, and brains
connect by **cloning into each other's `raw/` folders**: code repo → code
brain's raw; member brains → team brain's raw (ingested with conflict
resolution). They agreed to dogfood Brain Sense on itself for the demo and
reconvene at 3 PM ([[2026-06-09-brain-sense-pitch-review]]).

## Key points
- **Templates over regeneration**: wizard creates brains pre-structured but
  empty; bootstrap script interviews the user ("what is the project about,
  what are your opinions").
- **Connected brain structure**: code brain clones the code repo into `raw/`
  and ingests it into **factual** ("not creative") Diátaxis-style docs; team
  brain clones member brains into `raw/` and ingests with conflict resolution
  ([[code-as-ground-truth]], [[team-brain-merging]]).
- **Diátaxis** discovered via a CSIT-team blog; a Claude skill exists; the
  code-brain template structures docs that way.
- **Pitch narrative**: drift between team understanding and actual code,
  amplified by AI/vibe coding — Asela: "Actual code goes in its own different
  path, and the understanding of the code goes on a different line." He admits
  he hasn't read the generated code (verified via Playwright videos/logs) —
  itself evidence for the pitch.
- **Demo format** (per Annabel): Round 1 is a 5-minute elevator-pitch-style
  presentation with live demo; organizers said **no slides** — Asela still
  wants 1–2 infographics ("slides are still cooking").
- **Dogfooding the demo**: team brain on the Brain Sense project itself (own
  conversation logs ingested); Brain Sense codebase as the code-brain source;
  recommend Whisper voice logging — "If we ask them to write notes, no one
  will do it."
- **Deadline**: Friday 2026-06-12; possible extension to Monday 06-15 — "we
  should not target for that."
- **Quality concern** (Asela, repeated): most code is vibe-coded/unreviewed;
  top priority is to *use the app as developers* and verify it's meaningful.
- Git workflow: push directly to remote, no PR ceremony (3 people).
- Misc: Asela used the CSIT API key (Opus access); Ameen unwell + dental
  appointment, left early.

## Decisions
- **[[brain-templates-two-flavors]]** — 6 template repos; wizard instantiates
  from them; flavor chosen at team creation (softens
  [[adopt-ontology-based-ingestion]] into a user choice).
- Connected-brain wiring via raw-folder cloning.
- Wizard UX: single screen — project name, description, members; code repo URL
  optional; hide Git plumbing.
- Dogfood Brain Sense on itself for the demo; pitch = drift narrative.
- Reconvene 3 PM same day.

## Action items (as of this meeting)
- Asela: zip & share the 6 brain templates (today); finish pitch slides;
  schedule the 3 PM call.
- Ameen: commit & push before leaving; afternoon — integrate templates into
  the wizard, optional code-repo-URL field, single-screen cleanup.
- Annabel: finish 06-08 tasks, then dogfood the shared brain zips.
- All: use the app hands-on and feed findings back before 06-12.

## People → [[asela-illayapparachchi]], [[ameen-a]], [[annabel-tukiman]]
## Related → [[brain-sense]], [[brain-sense-planner]], [[2026-06-08-brain-sense-prototype-walkthrough]], [[2026-06-09-brain-sense-pitch-review]]
