---
name: literature-search
description: "Comprehensive literature and artifact search for mathematics, computer science, and data science. Use when: (1) building a paper set, (2) checking state of the art, (3) linking papers to code or benchmarks, (4) assembling a bibliography."
metadata: { "openclaw": { "emoji": "search" } }
---

# Literature Search (Meta Skill)

Orchestrate reproducible literature searches across the main sources used in math, CS, and data science. Always execute real API calls or tool queries. Never rely on memory for paper metadata.

## Priority Order of Databases

1. **arXiv** for math, theory, ML, and fast-moving technical work
2. **DBLP** for CS conference and journal coverage
3. **OpenReview** for modern ML/AI conferences and review threads
4. **Semantic Scholar / OpenAlex** for cross-source ranking, citation graph, and metadata enrichment
5. **Papers With Code / Hugging Face / GitHub** for artifacts and benchmark linkage
6. **Crossref** for DOI lookup and citation cleanup

Use Crossref as a metadata source, not as the primary discovery engine.

## Mandatory Search Protocol

1. Start with the dominant source for the domain:
   - math/theory: arXiv
   - CS systems/theory: DBLP + arXiv
   - ML/data science: OpenReview + arXiv
2. Enrich metadata and citation context with Semantic Scholar or OpenAlex.
3. Link the top papers to code, benchmark tables, datasets, model cards, or notebooks.
4. Deduplicate by DOI, arXiv ID, OpenReview URL, or normalized title.
5. Run citation chaining on 3-5 seed papers.
6. Log the search terms, filters, date range, and sources used.

## Search Quality Checklist

- [ ] At least one primary source for the domain was queried directly
- [ ] Each paper has a real identifier: DOI, arXiv ID, OpenReview URL, DBLP URL, or publisher link
- [ ] Benchmark or artifact links were checked when relevant
- [ ] Citation counts and venue data came from a tool result, not memory
- [ ] Preprint and published versions were merged or explicitly distinguished

## Output Format

```text
[1] Title
    Authors (Year) - Venue
    IDs: DOI / arXiv / OpenReview / DBLP
    Why it matters: one sentence
    Artifacts: GitHub / Papers With Code / Hugging Face / none
    URL: https://...
```

## Zero-Hallucination Rule

Every citation detail must come from a tool result in this conversation.

- NEVER fabricate paper titles, authors, DOIs, citation counts, or venue names
- NEVER say "a well-known study by X et al." without having searched for it first
- If a search returns 0 results, report that honestly
- If a tool returns partial metadata, report only what the tool returned
- Before presenting any paper, verify that it was returned in this conversation
