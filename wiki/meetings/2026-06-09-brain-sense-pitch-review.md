---
type: meeting
title: Brain Sense — Pitch Deck Review & Final-Sprint Plan
date: 2026-06-09
client: "[[apec-ai-hackathon]]"
tags: [pitch, knowledge-drift, video, pii]
sources: ["[[raw/transcripts/GMT20260609-070157_Recording.transcript.vtt]]"]
duration: ~37 min
attendees: ["[[asela-illayapparachchi]]", "[[ameen-a]]", "[[annabel-tukiman]]"]
---

# 2026-06-09 (afternoon) — Pitch Review & Final Sprint

Review of Asela's ~40-slide **Reveal.js deck** (generated via Whisper voice
notes + Superpowers; `docs/presentation/index.html` in the repo) that reframes
Brain Sense around **[[knowledge-drift]]** — "closing the gap between your code
and what you think it does" — plus final-sprint task split before the
**2026-06-12, 22:59 Pacific** submission.

## Summary
The deck pitches drift as **cognitive debt** (analog of technical debt; GitHub
stats: copy-paste up 4%, refactoring down, churn up in the AI era), the
three-brain model (code = objective, individual = subjective, team =
intersubjective), two brain modes, hard rule "disagreements are never silently
merged" with claim states **supported / contradicted / not covered**, future
bets (team simulation, "onboarding by story", department/org brains), and a
competitive slide (Confluence wikis = manual & stale; Glean = objective-only
RAG; Stack Overflow = disconnected Q&A). The team debated AI-hallucination
skepticism, concretized the PII guardrail to **GitLeaks/TruffleHog as Claude
pre-commit hooks** ([[pii-guardrail-at-merge]]), and planned video production
around availability constraints.

## Key points
- **Hallucination debate**: Ameen — judges will press ("everyone's going to be
  doing AI… 100 teams"); Annabel — grounding in brain wikis + evidence reduces
  it; decided to address it *implicitly* via "grounded in objective truth," no
  dedicated slide; deck to be trimmed toward 8–10 slides.
- **Dev status**: Ameen pushed team-members + team-brain repo creation that
  morning; **code-brain repo not yet created** — blocked on Asela pushing his 6
  local brains as templates.
- **Bugs (Annabel)**: configure-page repo links broken (need localhost:3000
  URLs); brain repos lack a template; Git-token field doesn't auto-fill →
  remove it.
- **Demo data**: ingest a realistic scenario with conflicts (Ameen has a
  "scenario play"); show conflicts resolved and meaningful outcomes — "the idea
  and the functionality may be the key."
- **Video plan**: nobody is a video editor; Annabel knows iMovie; Asela to
  trial a tool with automated silence removal; video on Wednesday 2026-06-10,
  fixes by Thursday 06-11. Constraints: Ameen possibly in office Thursday
  (mock interviews); **Annabel flies to the US Thursday morning**.
- **Mentor**: the team has a (busy) hackathon mentor; Annabel to open a group
  chat with him for feedback rather than booking a meeting.
- Asela on "holidays" but working; has a tech-lead training session 06-10 and
  may be unavailable Thursday 06-11.

## Decisions
- Finish everything by **Thursday 2026-06-11**; video on Wednesday 06-10.
- No explicit hallucination slide; trim deck to pitch length.
- **GitLeaks/TruffleHog via Claude pre-commit hooks** as the PII mechanism —
  now applied at ingestion/commit on individual brains, not only at merge.
- Remove the Git-token field; show localhost URLs.
- Group-chat the mentor; next meeting 2026-06-10 10:30.

## Action items (as of this meeting)
- Asela: push the 6 template brains + wizard fixes; ping team — 06-09.
- Ameen: research GitLeaks/TruffleHog-style PII hooks — by 06-10.
- Annabel: test querying team & code brains; create mentor group chat.
- Ameen + Annabel: after Asela's ping, end-to-end test (new project →
  individual brains → team brain).
- All: finalize slides + start video at the 06-10 10:30 meeting; submit by
  06-12 22:59 PT.

## People → [[asela-illayapparachchi]], [[ameen-a]], [[annabel-tukiman]]
## Related → [[brain-sense]], [[knowledge-drift]], [[2026-06-09-brain-sense-morning-sync]], [[pii-guardrail-at-merge]]
