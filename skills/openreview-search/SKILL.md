---
name: openreview-search
description: "Search OpenReview submissions, venues, and review discussions for CS/ML conferences. Use when: (1) checking whether a paper is under review or published via OpenReview, (2) retrieving venue-specific metadata for ICLR/NeurIPS/ICML-style workflows, (3) inspecting rebuttals, comments, or decision status. NOT for: general paper search without venue context."
metadata: { "openclaw": { "emoji": "🗂️", "requires": { "bins": ["curl", "python3"] } } }
---

# OpenReview Search

Use OpenReview when venue context matters more than generic metadata.

## When to Use

- Find ICLR / NeurIPS / ICML / COLM / ARR submissions
- Check acceptance, rejection, revision, or discussion state
- Inspect review threads, author responses, and decisions
- Resolve whether an arXiv paper has a conference submission trail

## Common Queries

```bash
# Search notes by keyword
curl -s "https://api.openreview.net/notes?content.title=transformer&limit=5"

# Search by venue group
curl -s "https://api.openreview.net/notes?invitation=ICLR.cc/2025/Conference/-/Submission&limit=10"
```

## Workflow

1. Find the paper by title or author.
2. Record venue, year, note id, and status.
3. Check whether reviews or author responses are public.
4. Distinguish submission metadata from final published metadata.
5. Link the OpenReview record back to arXiv, DBLP, or the final proceedings entry.

## Verification Rules

- Do not assume OpenReview implies acceptance.
- Do not treat discussion comments as final paper claims.
- Keep submission title and camera-ready title separate if they differ.
- Report when a venue hides reviews or decisions.
