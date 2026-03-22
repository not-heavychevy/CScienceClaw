---
name: scienceclaw-reasoning
description: "Perform multi-step reasoning, proof construction, causal analysis, and logical argumentation for mathematics, computer science, and data science."
metadata: { "openclaw": { "emoji": "reason" } }
---

# ScienceCLAW Reasoning

Perform multi-step technical reasoning, proof construction, causal analysis, and logical argumentation for mathematics, computer science, and data science.

## When to Use

- Deriving conclusions from premises or constraints
- Writing a proof or proof sketch
- Evaluating competing hypotheses against evidence
- Reasoning about causality, confounding, or counterfactuals in data science
- Checking whether an argument or derivation is logically valid

## When NOT to Use

- Simple factual questions -- use `scienceclaw-qa`
- Literature search or paper retrieval -- use `scienceclaw-retrieval`
- Paper summarization -- use `scienceclaw-summarization`
- Pure extraction from documents -- use `scienceclaw-ie`

## Core Workflow

1. State the problem precisely.
2. Identify assumptions and what must be shown.
3. Choose a reasoning pattern: direct proof, contradiction, induction, reduction, causal graph, or counterexample.
4. Execute each step explicitly.
5. Validate the conclusion against assumptions, edge cases, and known constraints.

## Domain Patterns

- **Mathematics**: direct proof, contradiction, induction, construction, extremal argument
- **Theory CS**: reduction, complexity analysis, approximation or regret bounds
- **Data Science**: causal graphs, identification assumptions, estimator validity, robustness checks
- **Systems / ML**: reasoning about resource tradeoffs, failure modes, and ablation logic

## Verification Hooks

When possible, pair reasoning with computation:

- symbolic algebra with SymPy
- small-case enumeration for combinatorics
- simulation for probabilistic or statistical arguments
- numerical checks for optimization or approximation claims

## Output Pattern

```text
Problem: [statement]
Assumptions: [list]
Plan: [reasoning strategy]
Steps:
1. ...
2. ...
Conclusion: [result]
Checks: [edge cases, counterexamples, computational checks]
```
