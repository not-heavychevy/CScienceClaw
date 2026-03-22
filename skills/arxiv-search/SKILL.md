---
name: arxiv-search
description: "Search arXiv for preprints in mathematics, computer science, statistics, and electrical engineering. Use when finding preprints by topic, author, category, or arXiv ID."
metadata: { "openclaw": { "emoji": "arxiv", "requires": { "bins": ["curl"] } } }
---

# arXiv Search

Search arXiv preprints via the public Atom API. This repo prioritizes arXiv for math, CS, statistics, and related quantitative fields.

## API Endpoint

```bash
curl -s "http://export.arxiv.org/api/query?search_query=all:transformer+attention&start=0&max_results=5"
```

## Query Syntax

- Field prefixes: `ti:`, `au:`, `abs:`, `cat:`, `all:`
- Boolean operators: `AND`, `OR`, `ANDNOT`

Example:

```bash
curl -s "http://export.arxiv.org/api/query?search_query=au:bengio+AND+cat:cs.LG+AND+ti:attention&max_results=10"
```

## Relevant Category Codes

- **CS**: `cs.AI`, `cs.CL`, `cs.CV`, `cs.LG`, `cs.DB`, `cs.DS`, `cs.SE`
- **Math**: `math.AG`, `math.AP`, `math.CO`, `math.NT`, `math.OC`, `math.PR`, `math.ST`
- **Statistics**: `stat.AP`, `stat.CO`, `stat.ML`, `stat.TH`
- **EESS**: `eess.AS`, `eess.IV`, `eess.SP`, `eess.SY`

## Best Practices

1. Use `sortBy=submittedDate&sortOrder=descending` for recent work.
2. Combine `cat:` with keywords for focused searches.
3. Use `id_list` for direct lookups.
4. Treat arXiv IDs as stable identifiers even when a later DOI exists.

## Zero-Hallucination Rule

Every paper title, author, date, and identifier must come from an actual API response in this conversation.
