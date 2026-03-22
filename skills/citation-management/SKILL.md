---
name: citation-management
description: Citation management for mathematics, computer science, and data science. Use when you need to verify paper metadata, generate BibTeX, clean references, or keep citations consistent across papers, benchmarks, and software artifacts.
allowed-tools: [Read, Write, Edit, Bash]
license: MIT License
metadata:
    skill-author: K-Dense Inc.
---

# Citation Management

Manage citations systematically throughout the research and writing process. This skill covers DOI, arXiv, DBLP, OpenReview, Crossref, software citations, and dataset citations.

## When to Use This Skill

- Searching for a specific paper by DOI, arXiv ID, title, or venue
- Converting identifiers into properly formatted BibTeX
- Extracting complete metadata for citations
- Validating existing citations for accuracy
- Cleaning and formatting BibTeX files
- Building a bibliography for a manuscript or thesis
- Checking for duplicate or conflicting citations
- Citing software and datasets separately when they materially affect the result

## Core Workflow

### Phase 1: Canonical Record Lookup

Preferred lookup order:

1. DOI or arXiv ID if already known
2. OpenReview or DBLP page for CS conference papers
3. Crossref or Semantic Scholar for metadata enrichment
4. Publisher page when identifiers conflict

### Phase 2: Metadata Extraction

Convert paper identifiers into complete citation metadata.

```bash
# Convert single DOI
python scripts/doi_to_bibtex.py 10.1038/s41586-021-03819-2

# Extract from arXiv ID
python scripts/extract_metadata.py --arxiv 2103.14030

# Batch extraction from file
python scripts/extract_metadata.py --input identifiers.txt --output citations.bib
```

Preferred metadata sources:

1. **Crossref API** for DOI-backed journal and conference papers
2. **arXiv API** for preprints in math, CS, statistics, and adjacent fields
3. **DBLP / OpenReview** for conference metadata and proceedings placement
4. **DataCite API** for datasets, software, and other artifacts

### Phase 3: BibTeX Formatting

Common entry types:

- `@article`
- `@inproceedings`
- `@book`
- `@misc` for preprints, software, and datasets

```bibtex
@misc{citationkey,
  title        = {Artifact or Preprint Title},
  author       = {Author, A.},
  year         = {2025},
  howpublished = {\url{https://...}},
  note         = {GitHub repository or preprint}
}
```

## Practical Rules

- Prefer DOI-backed records when both DOI and preprint metadata exist.
- Keep arXiv IDs for preprints even when a later DOI exists.
- Cite software and datasets separately when they materially affect the result.
- Normalize conference names consistently, for example `NeurIPS`, `ICML`, `ICLR`, `ACL`, `KDD`.
- Remove non-target biomedical-only fields and identifier flows from this repo's default citation workflows.

## Zero-Hallucination Rule

Every citation field must come from a real record returned by a tool in this conversation. If sources disagree, surface the conflict and prefer the canonical publisher or DOI record.
