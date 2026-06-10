---
type: concept
title: Code as Ground Truth (noumenon vs phenomenon)
tags: [theory, claim-verification, architecture]
source: "[[2026-06-03-brain-sense-ontology-deep-dive]]"
---

# Code as Ground Truth

The principle behind [[brain-sense]]'s **code analyzer** component: when a
conversation makes a factual claim about the system, the **code** — not anyone's
memory — is the arbiter.

## Philosophical framing (Kant)
- **Noumenon** = the thing as it actually is. The **code** is the noumenon:
  objective, physical, readable by anyone, does exactly and only what it says.
- **Phenomenon** = the subjective construct in the mind. **Conversation / the
  wiki** is the phenomenon — personal, interpretive ([[tacit-knowledge]]).
- There is always a **mismatch**: we *think* the machine does X; it may do Y.
  (Asela's Matrix analogy: Neo meeting the Architect.)

## Mechanism: claim verification
1. From conversations, extract **claims** — atomic, verifiable statements (split
   complex sentences into simple ones). Referenced **Claimify** (Microsoft) as an
   illustration of claim extraction; not a hard dependency.
2. Capture **expertise claims / utterances** (e.g. "our codebase already does
   authorization").
3. **Verify each claim against the code** — ideally via a *second brain of the
   code* (more factually correct) — and alert when a claim is not actually true.

## Role in the architecture
This is the third of the [[brain-sense]] **three components**: ingestion →
merger → **code analyzer**. "Code analyzer is whatever the AI is doing" — the
spot where AI-written code is checked against what the team believes it does.

## Realized as the Code Brain (2026-06-08/09)
The code analyzer is now the **Code Brain**: the code repo is cloned into the
brain's `raw/` folder and ingested — with an explicit instruction to be
**factual, not creative** — into human-friendly, **Diátaxis**-structured wiki
documentation ("like a code RAG, but more human-friendly"). Rationale (Asela):
the team brain "can divert from the reality"; the code brain is "the actual
reality." In the pitch this is the objective pole of [[knowledge-drift]].
The idea traces back to 2026-05-19's "subjective vs objective wiki" and the
fact-check-against-code job ([[2026-05-19-brain-sense-ideation]]).

## Related → [[tacit-knowledge]], [[knowledge-drift]], [[team-brain-value-propositions]], [[brain-sense]]
