---
name: notebook-reproducibility
description: "Review Jupyter notebooks and lightweight experiment pipelines for reproducibility. Use when: (1) cleaning up exploratory notebooks into repeatable workflows, (2) checking hidden state, (3) validating environment capture, or (4) turning notebook work into reportable experiments."
metadata: { "openclaw": { "emoji": "📓" } }
---

# Notebook Reproducibility

Use this skill for data-science projects that live in notebooks.

## Checklist

- notebook runs top-to-bottom from a clean kernel
- seeds are set and recorded
- data inputs are explicit
- outputs are written to stable paths
- environment or dependency file exists
- figures and tables are regenerated, not hand-edited
- expensive steps are parameterized or cached intentionally

## Common Repairs

- move constants and paths into config
- extract reusable functions into scripts or modules
- replace hidden notebook state with deterministic cells
- add export steps for figures, metrics, and summary tables

## Deliverable

Produce a short reproducibility report plus a prioritized fix list.
