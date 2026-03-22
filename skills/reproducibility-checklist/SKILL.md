---
name: reproducibility-checklist
description: Reproducibility checklist for mathematics, computer science, and data science projects.
---

# Reproducibility Checklist

## Planning

- [ ] Main claim, theorem target, or benchmark objective stated clearly
- [ ] Confirmatory and exploratory analyses distinguished
- [ ] Evaluation protocol fixed before final test reporting

## Data and Artifacts

- [ ] Data source, version, and license documented
- [ ] Train/validation/test splits or folds documented
- [ ] Artifact links provided for code, checkpoints, and notebooks
- [ ] Dataset or generated examples archived where possible

## Code and Environment

- [ ] Analysis or training code is in a repository
- [ ] Environment specification provided (`requirements.txt`, `pyproject.toml`, `uv.lock`, `conda.yml`, or Dockerfile)
- [ ] Random seeds and hardware details documented
- [ ] README includes reproduction instructions

## Reporting

- [ ] Metrics, bounds, and uncertainty are reported clearly
- [ ] Ablations or sensitivity checks are included when relevant
- [ ] Deviations from the original plan are documented
- [ ] Limitations and failure modes are stated explicitly
