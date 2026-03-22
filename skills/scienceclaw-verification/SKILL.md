---
name: scienceclaw-verification
description: "Verify claims, calculations, benchmark reports, and citations in mathematics, computer science, and data science. Use when: (1) checking a claim against sources, (2) auditing metrics or statistics, (3) testing reproducibility claims, (4) reviewing references, (5) performing adversarial paper review."
metadata: { "openclaw": { "emoji": "check" } }
---

# scienceclaw-verification

Verify technical claims, calculations, benchmark reports, and citations with structured evidence-based workflows.

## When to Use

- Checking whether a claim is supported by the cited evidence
- Validating statistical analyses, confidence intervals, or reported metrics
- Verifying that an evaluation protocol is sound and fairly reported
- Fact-checking references to confirm they exist and support the claimed point
- Conducting adversarial review of a paper, report, or benchmark page
- Assessing reproducibility based on methods, code, and data availability

## When NOT to Use

- Generating new research content or hypotheses -- use `scienceclaw-generation`
- Answering general technical questions -- use `scienceclaw-qa`
- Summarizing papers or findings -- use `scienceclaw-summarization`
- Retrieving papers or building bibliographies -- use `scienceclaw-retrieval`
- Extracting structured information from papers -- use `scienceclaw-ie`

## Verification Workflow

1. Decompose the target into atomic claims.
2. Check whether each claim is stated by the cited source.
3. Recompute numbers or trace the protocol when possible.
4. Issue a verdict per sub-claim: `supported`, `partially supported`, `unverifiable`, `contradicted`, or `calculation error`.

## Common Statistical and Benchmark Checks

- p-value misuse or missing multiple-comparison correction
- Leakage between train and test data
- Invalid or missing confidence intervals
- Metric inflation from tuning on the test set
- Mismatch between tables, figures, appendices, and claimed numbers
- Missing seed variance or unstable single-run reporting

## Adversarial Review Focus

- **Methodology**: task definition, data provenance, preprocessing, split protocol, compute budget, baseline selection
- **Results**: numerical consistency, ablation completeness, seed variance, confidence intervals, figure accuracy
- **Citations**: reference existence verification, claim-attribution accuracy, missing related work, benchmark-source mismatch
- **Logic**: conclusion-evidence alignment, scope creep, unjustified generalization, unsupported causal language

## Domain-Specific Criteria

- **Mathematics**: theorem statement matches cited source, assumptions are explicit, notation is consistent, proof steps do not skip non-trivial transitions, asymptotic claims use the right quantifiers.
- **Algorithms / Theory CS**: complexity claims match the described model, approximation or regret bounds are stated under the correct assumptions, lower-bound references are accurate.
- **Systems**: hardware configuration is disclosed, workload and batch settings are comparable, throughput/latency claims match the measurement protocol, and comparisons use the same resource budget.
- **Data Science / ML**: benchmark version and split are correct, tuning leakage is absent, baselines are reproduced fairly, ablations cover the key components, and artifacts are sufficient for reproduction.

## Output Format

```text
Verification Report
Claim: [original claim]
Overall Verdict: [supported | partially supported | unverifiable | contradicted]
Confidence: [high | medium | low]

Sub-claims:
1. [claim] - [verdict] - [justification]

Evidence:
- [source-backed support or contradiction]

Errors Found:
- [critical | major | minor] [description]
```

## Zero-Hallucination Rule

All verdicts, citations, and numerical checks must be grounded in actual tool results from this conversation. If the needed data is missing, report the claim as partially supported or unverifiable instead of guessing.
