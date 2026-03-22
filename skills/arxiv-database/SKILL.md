---
name: arxiv-database
description: Search and retrieve preprints from arXiv via the Atom API. Use this skill when searching for papers in mathematics, computer science, statistics, and adjacent quantitative fields by keywords, authors, arXiv IDs, date ranges, or categories.
license: MIT
metadata:
    skill-author: Orchestra Research
---

# arXiv Database

This skill provides Python tools for searching and retrieving preprints from arXiv.org via its public Atom API.

## When to Use This Skill

- Searching for preprints in math, CS, ML, AI, statistics, and eess
- Looking up specific papers by arXiv ID
- Tracking an author's recent preprints
- Filtering papers by category such as `cs.LG`, `cs.CL`, or `math.OC`
- Downloading PDFs for technical analysis
- Building literature-review datasets for target domains

## Search Capabilities

- keyword search
- author search
- category filtering
- arXiv ID lookup
- PDF download

## Practical Guidance

- Use arXiv first for math and fast-moving CS/ML topics.
- Enrich citation counts and venue metadata with Semantic Scholar or OpenAlex.
- Keep arXiv IDs in downstream metadata even when a DOI exists later.
