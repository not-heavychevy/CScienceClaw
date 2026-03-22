---
name: scientific-writing
description: Assist with technical writing for mathematics, computer science, and data science: papers, survey sections, LaTeX, reviewer responses, and artifact-aware methods sections.
---

# Scientific Writing

Technical paper composition, LaTeX formatting, and scholarly communication.

## Paper Structure Templates

### Theory or Math Paper

1. **Problem statement**: precise definitions and assumptions
2. **Main results**: theorem list with scope and novelty
3. **Preliminaries**: notation and required lemmas
4. **Proof overview**: intuition before details
5. **Technical sections**: proofs, constructions, or reductions
6. **Limitations / future work**: conjectures, missing bounds, generalizations

### Empirical ML or Data Science Paper

1. **Title**: concise and specific
2. **Abstract**: problem -> method -> setup -> key result -> implication
3. **Introduction**: context -> gap -> contribution
4. **Methods**: data, preprocessing, model, training, compute
5. **Results**: main tables, ablations, failure cases
6. **Discussion**: interpretation, limitations, deployment or scaling issues
7. **References**: consistent citation style

### Systems Paper

1. Problem and workload
2. Design overview
3. Implementation details
4. Experimental setup
5. Performance and ablations
6. Limitations and deployment constraints

### Review / Survey Paper

1. Introduction with scope and search methodology
2. Taxonomy or organizing framework
3. Systematic coverage of subtopics
4. Synthesis and comparison
5. Open problems and future directions

## LaTeX Support

Useful packages:

- `amsmath, amsthm, amssymb, mathtools`
- `booktabs`
- `siunitx`
- `algorithm2e`
- `tikz/pgfplots`
- `cleveref`
- `subcaption`
- `listings` or `minted`

## Reviewer Response Template

```text
We thank the reviewer for the detailed feedback. Below we address each point.

Reviewer Comment 1: [quote]
Response: [answer]
Changes made: [page/section/table numbers]
```

Guidelines:

- Address every point explicitly
- Distinguish manuscript changes from rebuttal arguments
- For ML or systems work, cite exact tables, figures, seeds, and configs
- For theory work, point to theorem, lemma, and appendix locations

## Writing Quality Checklist

### Clarity

- One idea per paragraph
- Define notation before using it
- Prefer direct sentences for technical claims
- Avoid unexplained jargon

### Precision

- Quantify claims
- Distinguish theorem, conjecture, empirical trend, and heuristic
- Use hedging appropriately
- Report confidence intervals, variance, or seed spread when available

## Venue Conventions

- CS conferences usually expect concise numbered references and artifact-aware methods sections.
- Math venues expect theorem-first structure, formal definitions, and appendix-aware proof navigation.
- Data-science writing should document dataset provenance, splits, metrics, hyperparameters, and compute budget.

When unsure, adapt to the target venue's template and style guide.
