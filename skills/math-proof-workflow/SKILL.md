---
name: math-proof-workflow
description: "Structured workflow for theorem reading, notation tracking, proof decomposition, and symbolic verification. Use when: (1) reading math papers, (2) checking proof structure, (3) extracting lemmas and assumptions, or (4) turning derivations into a precise technical note."
metadata: { "openclaw": { "emoji": "∎" } }
---

# Math Proof Workflow

Use this skill when correctness depends on assumptions, notation, and proof structure.

## Workflow

1. Extract the exact statement of the theorem, lemma, or proposition.
2. List assumptions and notation before discussing the proof.
3. Decompose the proof into named steps.
4. Identify which steps are direct, deferred, heuristic, or omitted.
5. Use symbolic or numerical checks on local identities when feasible.
6. Record what is proven, sketched, conjectured, or left implicit.

## Output Format

- statement
- assumptions
- notation table
- proof skeleton
- local checks performed
- unresolved gaps

## Rules

- Never compress away assumptions.
- Never turn a proof sketch into a full proof.
- If a derivation depends on a cited result, label that dependency explicitly.
