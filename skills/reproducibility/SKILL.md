---
name: reproducibility
description: Promote research reproducibility through guidance on open code, open data, replication design, computational reproducibility, and transparent reporting for math, CS, and data science.
---

## When to Trigger

Activate this skill when the user mentions:

- reproducibility or replication
- open data or open code
- notebooks, environments, or containers
- benchmark transparency
- seeds, ablations, or artifact review

## Step-by-Step Methodology

1. Assess the current reproducibility state: methods, code, data, environment, and reported results.
2. Separate confirmatory claims from exploratory analyses.
3. Document data provenance, versions, and splits.
4. Share code with environment files, execution instructions, and fixed seeds where relevant.
5. Prefer containerization or locked environments for exact reruns.
6. For theory work, archive proof notes, generated examples, and symbolic checks.
7. For ML and data science, report compute budget, hyperparameters, seeds, and artifact links.

## Key Platforms and Tools

- GitHub / GitLab
- Zenodo
- Docker / Podman / uv / conda
- Jupyter and notebook export tools
- OSF or similar registries when pre-registration is appropriate

## Quality Checklist

- [ ] Data sources and versions documented
- [ ] Train/validation/test splits documented
- [ ] Code shared and runnable in a clean environment
- [ ] Dependencies pinned
- [ ] Random seeds or non-determinism documented
- [ ] Artifact links included
- [ ] Deviations from the planned analysis documented
