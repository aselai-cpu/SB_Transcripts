---
type: concept
title: Knowledge Drift / Cognitive Debt
tags: [pitch, core-concept, theory]
source: "[[2026-06-09-brain-sense-pitch-review]]"
---

# Knowledge Drift ("Cognitive Debt")

The central pitch framing of [[brain-sense]], crystallized in the Round 1 deck:
**"closing the gap between your code and what you think it does."**

## The claim
- Code is **objective**; understanding is **subjective**. The two drift apart.
- Drift is "silent, it compounds, and it is where incidents, bad estimates,
  and broken onboarding comes from."
- **AI makes it worse**: "AI generates code faster than the team can
  understand." People work via natural language and metaphors without reading
  source — Asela's own admission that he never read the prototype's generated
  code (verified only via Playwright videos) is itself the demonstration.
- Framed as **cognitive debt**, the analog of technical debt. Supporting GitHub
  stats cited: copy-pasted lines up 4%, refactoring lines down, code churn up
  in the AI era.

## How Brain Sense closes the gap
The three-brain model maps the philosophical poles ([[code-as-ground-truth]]):
**code brain** = objective truth; **individual brains** = subjectivity
(beliefs, rationales, tacit know-how — [[tacit-knowledge]]); **team brain** =
intersubjectivity ([[team-psychology-and-intersubjectivity]]). The team's
understanding is made explicit, checked against the code, and every gap
surfaces as a signal ([[assertions-and-tensions]]): claims are **supported /
contradicted / not covered**, and tensions are never silently merged
([[record-conflicts-dont-auto-resolve]]). When a tension surfaces, either the
understanding gets corrected or the code gets changed.

## Competitive positioning (deck)
- Wikis/Confluence: explicit but manual — nobody updates them.
- RAG-over-code (Glean): objective-only, no subjective layer
  ([[second-brain-vs-rag]]).
- Stack Overflow: explicit Q&A, disconnected from the code.
- Brain Sense: uniquely connects subjective + intersubjective layers grounded
  in objective truth.

Closing line: "Your team already knows more about the code than your codebase
shows, so let's stop losing it."

## Related → [[brain-sense]], [[code-as-ground-truth]], [[assertions-and-tensions]], [[team-brain-value-propositions]]
