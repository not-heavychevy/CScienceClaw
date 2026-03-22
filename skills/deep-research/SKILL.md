---
name: deep-research
description: Execute autonomous multi-step deep research for mathematics, computer science, and data science topics. Use when the user asks for a comprehensive literature and artifact review, state-of-the-art map, or technical landscape analysis.
---

# Deep Research

Autonomous multi-step research that searches papers and artifacts, reads source material, synthesizes findings, and produces a structured report.

## When to Use

- comprehensive literature review
- technical landscape analysis
- state-of-the-art mapping
- investigation of an open problem from multiple angles

## Research Strategy

### 1. Query Decomposition

Break the question into 3-5 sub-questions covering:

- problem definition
- current state of the art
- key baselines or theorem families
- benchmark or artifact status
- recent developments

### 2. Multi-Source Search

Search across:

1. arXiv / DBLP / OpenReview for primary papers
2. Semantic Scholar / OpenAlex for citation graph and metadata
3. Papers With Code / Hugging Face / GitHub for artifacts
4. direct PDFs or source repositories for full details

### 3. Source Evaluation

For each source note:

- publication type
- year and recency
- venue strength
- artifact availability
- direct relevance to the sub-question

### 4. Synthesis

Identify:

- points of consensus
- disagreements or weak comparisons
- reproducibility gaps
- strongest evidence vs. preliminary evidence

### 5. Structured Report

```markdown
# [Topic] - Deep Research Report

## Summary

## Problem Setup

## Current Methods or Results

## Benchmarks and Artifacts

## Open Problems or Weak Spots

## Sources
```
