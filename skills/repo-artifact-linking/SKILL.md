---
name: repo-artifact-linking
description: "Link papers to code repositories, datasets, benchmark pages, and released checkpoints. Use when: (1) building a paper-to-artifact map, (2) checking reproducibility assets, (3) tracing code ownership, or (4) preparing a technical review with artifact evidence."
metadata: { "openclaw": { "emoji": "🔗" } }
---

# Repo Artifact Linking

This skill turns a paper summary into a verifiable artifact map.

## Output Schema

For each paper, collect:

- paper id or citation
- official repo
- unofficial repos
- dataset links
- benchmark page
- model checkpoints
- demo / project page
- artifact status: `official`, `unofficial`, `missing`, or `unclear`

## Workflow

1. Start from the paper metadata.
2. Search for official code from author pages, paper abstract pages, or benchmark directories.
3. Separate official repos from reproductions.
4. Capture repository activity, README quality, environment files, and license.
5. Record missing links as missing, not implied.
