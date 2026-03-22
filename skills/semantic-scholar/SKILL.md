---
name: semantic-scholar
description: "Search Semantic Scholar for papers, citations, references, and recommendations in mathematics, computer science, and data science."
metadata: { "openclaw": { "emoji": "s2", "requires": { "bins": ["curl"] }, "primaryEnv": "S2_API_KEY" } }
---

# Semantic Scholar Search

Search academic papers with citation graph, author profiles, and recommendations via the Semantic Scholar API.

## Good Uses

- ranking candidate papers on a topic
- traversing citations and references
- finding related work from a seed paper
- enriching records with citation counts and external IDs

## Lookup Patterns

```bash
# Search by topic
curl -s "https://api.semanticscholar.org/graph/v1/paper/search?query=large+language+models&limit=5&fields=title,authors,year,abstract,citationCount,url"

# Lookup by DOI
curl -s "https://api.semanticscholar.org/graph/v1/paper/DOI:10.1038/s41586-021-03819-2?fields=title,authors,year,citationCount"

# Lookup by arXiv ID
curl -s "https://api.semanticscholar.org/graph/v1/paper/ARXIV:2301.07041?fields=title,authors,year,citationCount"
```

## Best Practices

- Use Semantic Scholar for citation context, not as the only discovery source.
- Prefer DOI or arXiv lookups when you already have an identifier.
- Pair top results with artifact search on GitHub, Papers With Code, or Hugging Face.

## Zero-Hallucination Rule

Every paper title, author list, citation count, and identifier must come from an actual API response in this conversation.
