---
name: scienceclaw-discovery
description: "Identify open problems, benchmark gaps, proof gaps, and reproducibility opportunities in mathematics, computer science, and data science. Use when the user wants novel but grounded research directions."
metadata: { "openclaw": { "emoji": "idea" } }
---

# Scientific Discovery Skill

Identify grounded research gaps and high-value technical directions in mathematics, computer science, and data science.

## When to Use

- "What are the open problems in this field?"
- "Are there connections between X and Y technical areas?"
- "What is unexplored in this space?"
- "How could a method from one subfield transfer to another?"
- "Identify a concrete next project from this literature."

## When NOT to Use

- Standard literature search -- use `literature-search`
- Writing a review paper -- use `scienceclaw-summarization`
- Fact-checking or claim auditing -- use `scienceclaw-verification`

## Discovery Modes

### 1. Research Gap Identification

1. Map what is already established.
2. Identify contradictions or weak comparisons.
3. Find under-explored settings, tasks, or assumptions.
4. Detect missing artifacts: code, datasets, proofs, ablations, or notebooks.
5. Assess whether the gap is scientifically meaningful and technically feasible.

### 2. Cross-Subfield Synthesis

- **Method transfer**: move an optimization, inference, or systems idea into a new domain
- **Concept bridging**: connect theorem techniques, architectures, or evaluation ideas
- **Artifact reuse**: repurpose datasets, simulators, or codebases for new questions
- **Benchmark reframing**: expose missing tasks, splits, or failure analyses

### 3. Novelty Assessment

Score ideas on:

- novelty
- feasibility
- expected impact
- compute or proof cost
- reproducibility risk

### 4. Minimal Validation Design

For each candidate direction, propose the smallest useful validation step:

- a missing lemma or proof sketch
- a benchmark slice or ablation
- a reproduction notebook
- a baseline comparison under the same budget

## Target Outputs

- Open problem list with evidence-backed motivation
- Benchmark gap report with missing tasks, metrics, or failure slices
- Reproducibility gap report with missing code, seeds, or dataset versions
- Proof roadmap with conjectures, reductions, or missing lemmas

## Anti-Patterns

- Vague "future work" with no concrete result or test
- Analogies that ignore assumptions or resource constraints
- Claiming novelty without checking closely related work
- Proposing evaluations that cannot be reproduced

## Zero-Hallucination Rule

All claimed gaps, links, and novelty assessments must be grounded in actual sources or explicit inference from those sources. Mark inference as inference.
