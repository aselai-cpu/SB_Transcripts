---
type: decision
title: Start with GCP, run locally on Docker
date: 2026-06-02
status: superseded
project: "[[brain-sense]]"
source: "[[2026-06-02-brain-sense-design-discussion]]"
---

# Decision: Start with GCP (run local-first on Docker)

> ⚠️ Superseded for Round 1 (2026-06-08): the prototype is **fully local** —
> Docker Compose (via Colima; Docker Desktop is on the TW banned list) +
> self-hosted Gitea, no cloud deployment needed ([[use-local-gitea]],
> [[2026-06-08-brain-sense-prototype-walkthrough]]). The GCP infra request
> *was* approved (emails from Neil, 2026-06-03; Amber looped in) and remains
> available for later phases.

**Decision.** Begin cloud setup on **GCP**, while keeping everything
**local-first on Docker**; also explore AWS as a fallback. Containers can deploy
to either GCP or AWS later.

**Why.** GCP project access (via NEO) persists longer than the AWS beach account,
whose resources are wiped **weekly**. Running locally avoids slow cloud deploy
loops during the hackathon. Guiding principle voiced: *"technology selection is
not the biggest problem, only the functionality."*

**How / status.**
- [[annabel-tukiman]] to request a GCP project via **NEO** and create a 3-person
  team ([[asela-illayapparachchi]] as contact email). Flow: Neo → production →
  Get started → Experiment and Innovation → create team.
- AWS beach account reachable via Okta ("AWS Request"); **Bedrock access
  currently denied** (was available earlier) — would need re-request.
- Storage on GitHub; consider a shared Claude sub-agent + common memory for setup.

## Related → [[brain-sense]]
