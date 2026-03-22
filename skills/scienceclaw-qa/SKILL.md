---
name: scienceclaw-qa
description: "Answer mathematics, computer science, and data science questions with evidence-based explanations and citations. Use when: (1) the user asks a technical question, (2) concept or method explanation is needed, (3) multiple sources must be reconciled. NOT for: long literature search, full-paper summarization, or adversarial verification."
metadata: { "openclaw": { "emoji": "qa" } }
---

# ScienceCLAW QA

Answer mathematics, computer science, and data science questions with evidence-based responses and domain-appropriate structure.

## When to Use

- The user asks how a theorem, algorithm, model, or method works
- The answer depends on published evidence or standard technical references
- You need to compare approaches, assumptions, or tradeoffs
- The user needs an explanation of results, metrics, or evaluation protocols

## When NOT to Use

- The task is primarily retrieval or bibliography building -- use `scienceclaw-retrieval`
- The task is a paper summary or survey synthesis -- use `scienceclaw-summarization`
- The task is a claim audit, benchmark audit, or recomputation -- use `scienceclaw-verification`
- The task is structured extraction from papers -- use `scienceclaw-ie`
- The task requires a full proof or formal derivation beyond concise explanation -- use `scienceclaw-reasoning`

## Methodology

Follow this four-step flow:

1. Identify the task type: theorem/concept, algorithm/systems, or statistical/ML method.
2. Retrieve evidence for any non-trivial factual claim or recent topic.
3. Answer directly before adding detail.
4. Separate established knowledge from open questions or caveats.

## Domain Patterns

- **Mathematics**: define objects precisely, state assumptions, distinguish theorem statement from proof idea, and note whether a claim is exact, asymptotic, or heuristic.
- **Computer Science**: explain the problem setting, algorithmic idea or systems mechanism, complexity/resource tradeoffs, and failure modes.
- **Data Science / ML**: identify the dataset or data-generating process, metric, evaluation protocol, and sources of bias or leakage.

## Source Priority

1. Standard textbooks, lecture notes, or canonical references for stable material
2. arXiv / conference / journal papers for current methods
3. Benchmark pages, repo docs, or model cards for implementation details
4. Blog posts or secondary explainers only when clearly labeled as secondary

## Response Structure Template

```markdown
## Answer

[Direct, concise answer to the question]

## Explanation

[Key definitions, assumptions, and mechanics]

## Evidence
[Citations or source-backed statements]

## Caveats
[Boundary conditions, unresolved points, or implementation pitfalls]
```

## Zero-Hallucination Rule

All factual claims, citations, and identifiers must come from actual tool results in this conversation. Do not invent papers, benchmark numbers, or theorem attributions.
