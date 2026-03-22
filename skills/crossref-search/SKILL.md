---
name: crossref-search
description: "Academic metadata search via Crossref API. Use when the user needs DOI resolution, citation metadata, venue metadata, or publisher information."
metadata: { "openclaw": { "emoji": "crossref", "requires": { "bins": ["curl"] } } }
---

# Crossref Search

Academic metadata search and DOI resolution via the public Crossref REST API.

## When to Use

- resolving a DOI to canonical citation metadata
- checking title, author, venue, or publisher info
- retrieving reference lists and funder metadata
- cleaning or normalizing BibTeX entries

## When NOT to Use

- full-text access or PDF download
- preprint-first discovery
- author profile analysis

## Best Practices

1. Use DOI lookups before free-text search when possible.
2. Add `mailto=user@example.com` for the polite pool.
3. Treat Crossref as metadata infrastructure, not as the primary discovery engine.

## Zero-Hallucination Rule

Every DOI, title, author list, and metadata field must come from an actual API response in this conversation.
