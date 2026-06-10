---
type: project
title: Brain Sense Planner
status: built
parent: "[[brain-sense]]"
tags: [component, setup-wizard, deliverable]
owner: "[[asela-illayapparachchi]]"
source: "[[2026-06-03-brain-sense-ontology-deep-dive]]"
---

# Brain Sense Planner

**Setup wizard for [[brain-sense]].** A web app that bootstraps a team's brains
so members don't start from a bare local machine.

## Evolution
- **2026-06-03** — conceived as a website creating GitHub team + member repos
  ([[2026-06-03-brain-sense-ontology-deep-dive]]); POC built that day by Asela
  ("I just let Claude decide what to do").
- **2026-06-04** — POC demoed ([[2026-06-04-brain-sense-merging-strategies]]):
  Dockerized React/Next.js + FastAPI + Postgres; wizard took project
  description, brain-repo links, optional code-repo link, GitHub token, members
  + GitHub usernames, and offered a downloadable **brain.zip** template. Future
  "passive" mode floated: Zoom API ingests conversations automatically.
- **2026-06-08** — GitHub plumbing dropped for local **Gitea**
  ([[use-local-gitea]]): backend auto-creates one org per project (team-brain +
  code-brain repos at setup; member repos when members are added); repo-URL and
  PAT fields removed ([[2026-06-08-brain-sense-prototype-walkthrough]]).
- **2026-06-09** — wizard instantiates brains from the **six template repos**
  and asks the user to pick summarization vs ontology flavor at team creation
  ([[brain-templates-two-flavors]]); target UX = a single screen (project name,
  description, members; code-repo URL optional); bootstrap script interviews
  the user. Known bugs: broken repo links on the configure page (need
  localhost URLs), Git-token field removed
  ([[2026-06-09-brain-sense-pitch-review]]).

## Status
Built and working (demoed by [[ameen-a]] on 2026-06-09 creating a project with
auto-provisioned local repos). Remaining: template integration polish, code-
brain repo creation, single-screen cleanup — all before the 06-12 submission.

## Related → [[brain-sense]], [[use-local-gitea]], [[brain-templates-two-flavors]], [[future-directions]]
