---
name: scienceclaw-retrieval
description: "Retrieve literature, benchmarks, datasets, and code artifacts for mathematics, computer science, and data science. Use when: (1) finding papers, (2) linking papers to repos or datasets, (3) building bibliographies, (4) tracing citation networks, (5) assembling benchmark context. NOT for: direct question answering, summarization, or numerical verification."
metadata: { "openclaw": { "emoji": "search" } }
---

# scienceclaw-retrieval

Retrieve literature and technical artifacts with reproducible search strategies, citation chaining, and artifact linking.

## When to Use

- Finding relevant papers on a mathematics, CS, or data-science topic
- Building a paper set for a survey, benchmark audit, or reading list
- Linking papers to code repositories, datasets, checkpoints, or notebooks
- Discovering follow-up work through citations, references, or venue metadata
- Verifying whether a claim is tied to a real paper, benchmark, or artifact

## When NOT to Use

- Answering a technical question directly -- use `scienceclaw-qa`
- Summarizing a known paper set -- use `scienceclaw-summarization`
- Extracting structured entities or tables -- use `scienceclaw-ie`
- Checking a calculation, proof step, or benchmark claim -- use `scienceclaw-verification`

## Source Priority

- **Mathematics**: arXiv, Crossref/OpenAlex, publisher pages, LaTeX-aware full text when available
- **Computer Science**: arXiv, DBLP, OpenReview, Semantic Scholar, OpenAlex, GitHub
- **Data Science / ML**: arXiv, OpenReview, Semantic Scholar, OpenAlex, Papers With Code, Hugging Face, GitHub
- **Metadata enrichment**: Crossref for DOI resolution, venue data, and BibTeX cleanup

## Retrieval Workflow

1. Define the retrieval target precisely: theory, algorithm, system, benchmark, dataset, or artifact.
2. Start with the highest-signal source for the domain rather than a generic search engine.
3. Expand with synonyms, author names, benchmark names, venue names, and identifier lookups.
4. Deduplicate by DOI, arXiv ID, OpenReview URL, or normalized title.
5. Run citation chaining on the top 3-5 papers to find predecessors and follow-ups.
6. Link each important paper to its code, dataset, benchmark page, model card, or notebook when available.
7. Record gaps explicitly: no code, missing dataset version, unclear metric, dead repository, or unpublished review.

## Domain-Specific Search Patterns

- **Math**: theorem names, notation variants, MSC keywords, canonical authors, and arXiv categories such as `math.OC` or `math.NT`
- **Theory / Algorithms**: problem name, complexity class, approximation ratio, lower bound, and conference venue
- **ML / Data Science**: benchmark name, dataset split, metric, backbone/model family, and code repository
- **Systems**: workload, hardware target, throughput/latency metric, and venue such as OSDI, SOSP, NSDI, or SIGMOD

## Ranking and Deduplication

- Rank first by topical relevance, then by venue quality, citation context, artifact availability, and recency.
- Prefer records with stable identifiers and accessible full text.
- Treat preprint and published versions as one work unless they materially differ; retain both only when appendices, proofs, or artifacts differ.

## Output Format

```text
Query: [topic]
Sources searched: [arXiv, DBLP, OpenReview, ...]
Results after deduplication: [count]

Top results:
1. [Title] | [Authors] | [Year] | [Venue]
   IDs: [DOI/arXiv/OpenReview]
   Why relevant: [1 sentence]
   Artifacts: [GitHub | Papers With Code | Hugging Face | none]
```

## Zero-Hallucination Rule

Every paper, identifier, citation count, benchmark name, and artifact link must come from an actual tool result in this conversation. If a source returns partial metadata, report it as partial.
