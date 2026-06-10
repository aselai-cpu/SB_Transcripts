---
type: person
title: Ameen A
tags: [team, brain-sense]
projects: ["[[brain-sense]]"]
---

# Ameen A

Team member on [[brain-sense]]. Named the project ("Brain Sense", 2026-05-20)
and repeatedly plays the **scoper/clarifier** role — trimming the vision to
what a hackathon can prove.

## Role & contributions
- Acted as the clarifier in the design discussions — pressed on the
  **second brain vs RAG** distinction ([[second-brain-vs-rag]]); pushed the
  single-team POC scope ([[scope-poc-single-team]]: "prove it on a small
  level"); pushed the ~200-word jargon-free submission abstract.
- Proposed the **Venn-diagram commonality merge** (push only common-domain
  content; sidestep conflict management) — one of the two strategies in
  [[team-brain-merging]]. Day-1 forerunner: the PR-consent workflow (all
  conversation participants must approve promotion to the team brain).
- Proposed and built **[[simulated-team-data-for-merging]]** — synthetic
  30-day team transcripts (JSON, with injected noise like coffee chat and an
  Arsenal game) powering the Playwright conflict scenarios.
- Raised the work-domain filtering problem (non-work topics like Formula 1
  produce no conflicts, so conflict-based merging won't catch them) and the
  cross-vocabulary entity-linking question.
- Implementing the **automated Gitea org/repo creation** + wizard
  simplification ([[use-local-gitea]]); pushed team-members + team-brain repo
  creation 2026-06-09; researching **GitLeaks/TruffleHog** PII hooks
  ([[pii-guardrail-at-merge]]).
- Pressed the judges-will-ask-about-**hallucination** concern in the pitch
  review ("100 teams… everyone's going to be doing AI") — led to the implicit
  "grounded in truth" framing ([[2026-06-09-brain-sense-pitch-review]]).

## Context
- Had a Sri Lankan university professor (Owen Newton Fernando) and former
  colleague (Tilani Fernando).
- Anthropic certification: finished courses 2 ("Claude API in Action" — the
  hardest) and 3 by 2026-06-04; AWS certs next.
- Staffing: released from the IMDA assignment (security clearance too slow;
  submitted 2026-03-30), heading to an **ESG** (private-sector) project; asked
  to prep for coding tests — availability in flux. Possibly in office Thursday
  2026-06-11 for mock interviews.
- His Claude CLI was quarantined by the **Sentinel** security tool after a
  Puppeteer-MCP scraping run (2026-06-04). Got the codebase running via
  **Colima** + Claude Code. Unwell on 2026-06-09 (dental appointment).

## Action items (as of [[2026-06-10-brain-sense-video-planning]])
- ~~PII filtering~~ **done**: built and pushed regex scrubbing hooks (emails/
  phones/cards/IPs at three pipeline points; names pass through — accepted
  POC gap). Superseded his own GitLeaks/TruffleHog research.
- Rehearse a 5-min Zoom presentation; mentor call 3 PM 06-10.
- Job **interview 2026-06-11**.

## Projects → [[brain-sense]]
## Meetings → [[2026-05-19-brain-sense-ideation]], [[2026-05-20-brain-sense-naming-and-submission]], [[2026-06-02-brain-sense-design-discussion]], [[2026-06-03-brain-sense-ontology-deep-dive]], [[2026-06-04-brain-sense-merging-strategies]], [[2026-06-08-brain-sense-prototype-walkthrough]], [[2026-06-09-brain-sense-morning-sync]], [[2026-06-09-brain-sense-pitch-review]], [[2026-06-10-brain-sense-video-planning]]
