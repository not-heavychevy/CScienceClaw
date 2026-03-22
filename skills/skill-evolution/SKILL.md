---
name: skill-evolution
description: "Track and improve skill effectiveness over time using reusable pattern libraries. Use when analyzing which tools or workflows work best for math, CS, and data-science tasks."
metadata: { "openclaw": { "emoji": "evolve" } }
---

# Skill Evolution

Track tool and strategy effectiveness across research tasks, propose improvements to existing skills, and maintain a reusable pattern library.

## When to Use

- After multiple research sessions to identify improvement opportunities
- "Which search strategies work best for ML benchmark audits?"
- "Propose improvements to the literature-search skill"
- "Store this successful analysis pattern for reuse"

## Pattern Structure

```json
{
  "pattern_id": "ml-benchmark-audit-v2",
  "name": "ML Benchmark Audit",
  "domain": ["machine-learning", "data-science"],
  "task_type": "verification",
  "version": 2,
  "description": "Audit benchmark claims and artifact quality",
  "steps": [
    "Search papers in arXiv and OpenReview",
    "Enrich records with Semantic Scholar or OpenAlex",
    "Link code, datasets, and model cards",
    "Check splits, metrics, and ablations",
    "Record missing artifacts and reproducibility gaps"
  ],
  "tools_used": ["literature-search", "semantic-scholar", "repo-artifact-linking"],
  "success_rate": 0.85,
  "times_used": 12
}
```

## Improvement Signals

- repeated tool failures
- stale API guidance
- missing artifact checks
- user corrections
- patterns that transfer across math, CS, and data science

## Best Practices

1. Wait for repeated usage before changing a skill.
2. Track both successes and failures.
3. Version reusable patterns.
4. Prefer improvements that reduce hallucination risk or improve reproducibility.
