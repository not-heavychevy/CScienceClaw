---
name: scienceclaw-classification
description: "Classify technical content by subfield, methodology, artifact type, and evidence quality within mathematics, computer science, and data science."
metadata: { "openclaw": { "emoji": "classify" } }
---

# Scientific Classification Skill

Classify and categorize technical content within mathematics, computer science, and data science.

## When to Use

- Classifying a paper by subfield or method family
- Tagging work as theory, systems, empirical ML, benchmarking, survey, or artifact
- Assessing maturity or evidence strength of a result
- Sorting a paper set for reading or review

## When NOT to Use

- Simple keyword extraction -- use `scienceclaw-ie`
- Full paper summarization -- use `scienceclaw-summarization`
- Fact verification -- use `scienceclaw-verification`

## Classification Dimensions

### 1. Domain

- **Mathematics**: algebra, analysis, geometry, probability, optimization, logic
- **Computer Science**: theory, systems, PL, security, graphics, NLP, vision, IR, databases
- **Data Science / ML**: statistics, supervised learning, generative modeling, causal inference, time series, benchmarking

### 2. Methodology

- theoretical
- algorithmic
- systems
- empirical
- survey / review
- artifact / dataset / benchmark

### 3. Evidence Maturity

- **Tier 1**: rigorous theorem or strong empirical validation with reproducible artifacts
- **Tier 2**: strong method paper with partial reproducibility or limited scope
- **Tier 3**: preliminary preprint, weak baselines, or missing artifact support

## Output Format

```text
Domain: [primary > secondary]
Methodology: [type]
Artifact Type: [paper | dataset | code | benchmark | notebook]
Evidence Tier: [1-3] - [justification]
Key Topics: [topic1, topic2, ...]
Confidence: [high | medium | low]
```
