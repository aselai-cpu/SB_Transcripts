# Index

Content catalog of the wiki. Every page listed under its category with a
one-line summary. Read this first when answering a query, then drill into pages.
Updated on every ingest.

## Clients
- [[apec-ai-hackathon]] — the regional hackathon context for Brain Sense (Round 1 = 5-min demo video, due 2026-06-12 22:59 PT).

## Projects
- [[brain-sense]] — hackathon project: an LLM second brain whose novelty is merging individual brains into a team brain; pitch = closing knowledge drift. *(hub)*
- [[brain-sense-planner]] — setup-wizard component: provisions Gitea org + team/code/member brain repos from templates. *(built)*

## People
- [[asela-illayapparachchi]] — team; originated the concept, built the prototype and brain templates; working through annual leave.
- [[ameen-a]] — team; named the project, scoper/clarifier, Venn merge + synthetic test data; Gitea automation + PII hooks.
- [[annabel-tukiman]] — team; infra/git plumbing, Playwright conflict scenarios, privacy conscience; mentor liaison.

## Meetings
- [[2026-05-19-brain-sense-ideation]] — origin meeting: "how can we build our team second brain?"; concept adopted, Zoom-first.
- [[2026-05-20-brain-sense-naming-and-submission]] — named "Brain Sense" / "Three A's"; brain hierarchy, theory, submission draft.
- [[2026-06-02-brain-sense-design-discussion]] — 2h design discussion + live demo; concept, merging, cloud, dogfood plan.
- [[2026-06-03-brain-sense-ontology-deep-dive]] — ontology-based ingestion, value props, tacit knowledge, 3-component architecture.
- [[2026-06-04-brain-sense-merging-strategies]] — Planner POC demo; Venn + query-driven merge strategies; simulated test data; PII mechanics.
- [[2026-06-08-brain-sense-prototype-walkthrough]] — weekend prototype: Gitea, three brains, stand-up sync, assertions/tensions; Colima switch.
- [[2026-06-09-brain-sense-morning-sync]] — six brain templates, connected-brain wiring, drift pitch narrative, dogfood-on-itself.
- [[2026-06-09-brain-sense-pitch-review]] — Reveal.js deck (knowledge drift / cognitive debt), hallucination debate, final-sprint plan.
- [[2026-06-10-brain-sense-video-planning]] — video storyboard agreed, PII regex scrubbing approved, deck → 15 slides; Neo repo + Zoom URL submission.

## Decisions
- [[core-novelty-brain-merging]] — the differentiator is merging brains into a team brain (origin 2026-05-19).
- [[zoom-transcripts-primary-source]] — Zoom transcripts first; opinionated about Obsidian.
- [[scope-poc-single-team]] — single-team POC; org/department merging stays hypothetical.
- [[build-on-karpathy-llm-wiki]] — adopt Karpathy's ingest/query/lint LLM-wiki base.
- [[start-with-gcp]] — GCP first ⚠️ superseded for Round 1 by fully-local Gitea/Colima.
- [[dogfood-individual-brains-then-merge]] — each member builds a brain, then merge; now also dogfooding Brain Sense on itself.
- [[adopt-ontology-based-ingestion]] — ontology-driven wiki variant; softened to a user-selectable flavor.
- [[pii-guardrail-at-merge]] — keep PII out of the shared team brain; built as regex scrubbing hooks (names gap accepted).
- [[simulated-team-data-for-merging]] — AI-generated fictional 30-day team transcripts to test merging.
- [[use-local-gitea]] — self-hosted local Gitea replaces GitHub; one org per project, auto-created repos.
- [[record-conflicts-dont-auto-resolve]] — record tensions, notify in-app, humans (team lead) resolve.
- [[brain-templates-two-flavors]] — six template repos (3 brain types × 2 flavors); flavor picked at team creation.

## Concepts
- [[second-brain-vs-rag]] — synthesis-at-ingest dual pass; agentic pre-synthesization; vs Glean/Notebook LM/Confluence.
- [[team-brain-merging]] — core merge mechanism: Venn + query-driven strategies, stand-up sync implementation.
- [[brain-hierarchy]] — main → shadow/project → team → department/org brains; soul, manifest filtering.
- [[assertions-and-tensions]] — implemented conflict model: stand-up sync → assertions (Postgres) → tensions → human resolution.
- [[knowledge-drift]] — pitch core: cognitive debt; code objective vs understanding subjective; AI widens the gap.
- [[meta-ethnography-and-cis]] — theory behind merging (reciprocal translation, CIS).
- [[ingestion-archetypes-ontologies]] — summarization vs ontology extraction; CQs, classes, tacitness metrics.
- [[tacit-knowledge]] — tacit vs explicit; why capture conversations.
- [[code-as-ground-truth]] — noumenon/phenomenon; verify claims against code; realized as the Code Brain.
- [[team-brain-value-propositions]] — onboarding, resurrection, misunderstanding-fix, claim-verify, spec-gap.
- [[team-psychology-and-intersubjectivity]] — Big Five/MBTI/Jung; intersubjectivity.
- [[future-directions]] — speculative value-add: analytics, simulations, archetype agents, onboarding-by-story, org brains.
- [[round1-presentation-plan]] — filed query: timed 5-minute Round 1 presentation plan (problem → demo → judge-proofing → vision).

## Sources
- _(transcript raw sources are summarized by their meeting pages above)_
