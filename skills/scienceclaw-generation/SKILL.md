---
name: scienceclaw-generation
description: "Generate hypotheses, proof plans, benchmark designs, and technical drafts for mathematics, computer science, and data science. Use when the user asks to propose a new direction, design an evaluation, or draft technical content."
metadata: { "openclaw": { "emoji": "generate" } }
---

# Scientific Generation Skill

Generate grounded research ideas, evaluation plans, and technical writing for mathematics, computer science, and data science.

## When to Use

- Proposing hypotheses or conjectures for a research question
- Designing a benchmark, ablation study, or proof roadmap
- Drafting a methods section, abstract, or contribution list
- Generating research questions for a topic after the literature has been reviewed

## When NOT to Use

- Running data analysis -- use `coding-agent`
- Literature searching -- use `literature-search`
- Verifying claims -- use `scienceclaw-verification`
- Pure information extraction -- use `scienceclaw-ie`

## Generation Types

### 1. Hypothesis or Conjecture Generation

1. State the observed gap or anomaly.
2. Tie it to the known literature or benchmark context.
3. Formulate a falsifiable claim or conjecture.
4. List assumptions, expected failure modes, and how to test it.

### 2. Evaluation Design

- **Math**: theorem decomposition, lemma plan, examples, counterexample search
- **CS**: baseline selection, complexity target, datasets, metrics, system constraints
- **Data Science / ML**: split protocol, ablations, seed counts, robustness checks, leakage controls

### 3. Technical Writing

- introduction framing
- methods and setup
- results narration
- limitations and future work

## Quality Criteria

All generated content must:

1. be grounded in known literature or explicit assumptions
2. be specific and testable
3. include feasibility or compute considerations
4. state what would disconfirm the proposal
5. distinguish supported statements from speculative ones

## Zero-Hallucination Rule

When generated content references prior work, all citations and factual claims must come from actual tool results in this conversation. Mark unverfied citations as suggestions, not facts.
