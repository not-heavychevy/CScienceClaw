---
name: benchmark-audit
description: "Audit benchmark claims in ML, NLP, IR, CV, and data-science papers. Use when: (1) validating claimed improvements, (2) checking metric definitions and splits, (3) inspecting baseline fairness, or (4) reviewing reproducibility gaps."
metadata: { "openclaw": { "emoji": "✅" } }
---

# Benchmark Audit

Use this skill when a paper's value depends on empirical results.

## Required Checks

- task name
- dataset name and version
- split policy
- metric definition
- baseline set
- ablations
- number of seeds or variance reporting
- code / config availability

## Failure Modes to Flag

- comparing against stale baselines
- undocumented preprocessing
- hidden test-set access
- tuning on the test set
- metric mismatch between paper and leaderboard
- cherry-picked checkpoint or seed
- code release that does not match the paper setup

## Output

Return an audit table with:

- claim
- evidence source
- verification status
- issue severity
- follow-up needed
