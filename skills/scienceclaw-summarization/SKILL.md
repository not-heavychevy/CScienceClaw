---
name: scienceclaw-summarization
description: "Summarize papers, benchmarks, datasets, and literature clusters in mathematics, computer science, and data science. Use when the user wants faithful technical condensation rather than new writing."
metadata: { "openclaw": { "emoji": "summary" } }
---

# scienceclaw-summarization

Summarize technical papers, benchmarks, datasets, and literature clusters with faithful representation of source material.

## When to Use

- Condensing a research paper into a brief technical summary
- Summarizing methods, experiments, proofs, or systems designs
- Synthesizing results from multiple papers into a survey note
- Producing technical briefs for readers who need fast orientation

## When NOT to Use

- Extracting structured data points or relations -- use `scienceclaw-ie`
- Retrieving or finding papers from databases -- use `scienceclaw-retrieval`
- Writing original research content or drafts -- use `scienceclaw-generation`
- Answering a specific technical question -- use `scienceclaw-qa`
- Verifying claims or checking statistical validity -- use `scienceclaw-verification`

## Summary Types

### Paper Brief

1. **Background** -- context and motivation
2. **Objective** -- the core problem or theorem
3. **Methods** -- approach, proof technique, dataset, or system design
4. **Results** -- key quantitative findings, guarantees, or empirical outcomes
5. **Conclusion** -- main takeaway and implications

### Benchmark Brief

1. **Task** -- what is being measured
2. **Data** -- dataset name, version, split, and scale
3. **Method** -- model, system, or pipeline
4. **Metrics** -- exact reported metrics
5. **Caveats** -- fairness, leakage, compute, or reproducibility issues

### Literature Synthesis

1. **Scope** -- topic, venues, and date range
2. **Taxonomy** -- method families or proof strategies
3. **Consensus** -- what multiple sources agree on
4. **Disagreements** -- conflicting results or assumptions
5. **Open gaps** -- missing artifacts, weak evaluation, unresolved theory

## Domain-Aware Terminology

- **Mathematics** -- preserve notation, theorem names, assumptions, and asymptotic qualifiers
- **Computer Science** -- keep benchmark names, architecture terms, dataset identifiers, and metric abbreviations
- **Data Science / ML** -- keep split names, evaluation protocol, hyperparameters, and uncertainty reporting
- **Systems** -- keep hardware, throughput, latency, memory, and scale descriptors

## Output Template

```text
Title: [paper or topic]
Source: [venue, year]
Summary Type: [paper brief | benchmark brief | literature synthesis]

Summary:
[faithful condensed summary]

Key Results:
[metrics, bounds, or theorem statements]

Limitations:
[major caveats]
```

## Quality Criteria

1. Faithfulness -- no claims beyond the source
2. Completeness -- include both gains and limitations
3. Precision -- preserve exact metrics, bounds, assumptions, and notation
4. Neutrality -- do not oversell results
5. Clarity -- compress without flattening technical meaning
6. Traceability -- every claim maps back to a source passage or tool result

## Zero-Hallucination Rule

All factual claims, citations, metrics, and identifiers must come from actual tool results in this conversation. If the source is incomplete, keep the summary incomplete rather than guessing.
