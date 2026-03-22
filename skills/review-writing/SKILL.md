---
name: review-writing
description: Write literature reviews and survey sections for mathematics, computer science, and data science from an outline and a verified paper set.
---

# Review Writing

Use this skill when the user asks to write a literature review, survey paper, or one survey section from an outline and a verified paper set.

## Workflow

### 1. Validate the Outline

- Check that each section maps to a coherent subtopic.
- Merge sections that would rely on the same paper set.
- Split sections that mix theory, systems, and empirical evaluation without a clear bridge.

### 2. Build the Paper Set

- Use `literature-search` to gather 10-30 candidate papers per section.
- Deduplicate by DOI, arXiv ID, OpenReview URL, or normalized title.
- Tag each paper as one of: `foundational`, `method`, `comparison`, `artifact`, `gap`, `benchmark`.

### 3. Group the Evidence

Organize papers into a narrative structure such as:

- historical setup and milestones
- current dominant approaches
- comparisons and failure modes
- open problems and missing artifacts

### 4. Draft the Section

Each section should:

- open with the section's scope and why it matters
- synthesize papers into a narrative rather than a list
- compare assumptions, methods, metrics, and limitations
- end with a transition to the next section or an explicit open problem

### 5. Review Before Finalizing

- Verify every citation against the paper set
- Remove unsupported claims
- Check notation and terminology consistency
- Ensure benchmark numbers and theorem claims are source-backed

## Domain-Specific Emphasis

- **Mathematics**: organize by theorem families, proof techniques, or conjectures.
- **Computer Science**: organize by problem framing, architecture, system design, or complexity tradeoffs.
- **Data Science / ML**: organize by dataset, metric, baseline family, and reproducibility quality.

## Output Pattern

```markdown
## Section Title

[Motivation and scope]

[Synthesis of the main method families or result clusters]

[Critical comparison: assumptions, metrics, proof technique, compute, or artifact quality]

[Open gaps and transition]
```

## Zero-Hallucination Rule

Only cite papers that were actually retrieved and verified in the current workflow. Never invent citations, venues, or benchmark numbers.
