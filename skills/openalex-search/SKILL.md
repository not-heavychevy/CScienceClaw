---
name: openalex-search
description: "Open academic metadata via OpenAlex API. Use when the user needs author profiles, institution data, concept mapping, open-access links, or citation metadata."
metadata: { "openclaw": { "emoji": "openalex", "requires": { "bins": ["curl"] } } }
---

# OpenAlex Search Skill

Query OpenAlex for works, authors, institutions, concepts, and open-access metadata.

## When to Use

- finding papers by an author
- checking citation metadata for a paper
- mapping related concepts or venues
- finding open-access versions of papers

## When NOT to Use

- full-text access or PDF parsing
- arXiv-first preprint search
- DOI-only cleanup where Crossref is simpler

## Practical Guidance

- Use OpenAlex to enrich records found on arXiv, DBLP, or OpenReview.
- Add a `mailto` parameter for the polite pool.
- Prefer work IDs and DOI lookups over loose keyword search when possible.

## Zero-Hallucination Rule

Every paper title, author, DOI, citation count, and metadata detail must come from an actual API response in this conversation.
