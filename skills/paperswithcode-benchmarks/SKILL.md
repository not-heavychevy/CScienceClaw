---
name: paperswithcode-benchmarks
description: "Use Papers With Code to connect papers to tasks, datasets, code repositories, and leaderboard results. Use when: (1) checking benchmark status, (2) finding official or claimed implementations, (3) locating task/dataset leaderboards, or (4) comparing reported results across papers."
metadata: { "openclaw": { "emoji": "📊", "requires": { "bins": ["curl", "python3"] } } }
---

# Papers With Code Benchmarks

Use this skill for benchmark-driven technical reviews.

## When to Use

- Verify whether a paper reports state-of-the-art results
- Find the benchmark task and dataset page
- Link papers to repositories and leaderboard entries
- Compare claimed numbers against public benchmark tables

## Workflow

1. Identify the exact task and dataset names from the paper.
2. Search Papers With Code for the task page.
3. Compare the paper's claimed metric against leaderboard entries.
4. Record whether the code is official, unofficial, or missing.
5. Flag metric mismatch, split mismatch, or stale leaderboard data.

## Audit Checklist

- Exact benchmark name captured
- Exact metric captured
- Dataset split identified
- Code status identified
- Claimed result vs leaderboard result compared
- Missing or ambiguous artifact links noted explicitly
