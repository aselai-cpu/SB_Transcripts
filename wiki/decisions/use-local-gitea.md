---
type: decision
title: Use self-hosted local Gitea instead of GitHub
date: 2026-06-08
status: decided
project: "[[brain-sense]]"
source: "[[2026-06-08-brain-sense-prototype-walkthrough]]"
---

# Decision: Local Gitea, not GitHub

**Decision.** All brain repositories live on a **self-hosted Gitea** server
running locally in Docker — no GitHub, no remote git hosting for the hackathon.
"Everything is local… that will make our lives easy" (Asela).

**Why.** No PATs/API keys to manage or store (kills the Git-token UI field and
the PAT-in-database question), low memory footprint, fully local — and it
dissolves the repo-privacy concern for Singapore public-sector sensitivity that
GitHub raised. Surfaced by Asela's Claude-assisted exploration; supersedes
[[annabel-tukiman]]'s GitHub + per-project-PAT research (06-04→06-08).

**How.**
- One Gitea **organization per project**: one team-brain repo, one code-brain
  repo, one repo per member.
- Backend **auto-creates** all repos (team/code brains at project setup; member
  repos when a member is added) — users never enter repo URLs or tokens.
- Runs under Docker Compose; local dev via **Colima** (Docker Desktop is on the
  Thoughtworks banned-software list).

**Consequences.** Parks [[start-with-gcp]] for Round 1 (no cloud deployment
needed); simplifies the [[brain-sense-planner]] wizard to a single screen.

## Related → [[brain-sense]], [[start-with-gcp]], [[brain-sense-planner]]
