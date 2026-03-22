---
name: scienceclaw-ie
description: "Extract structured information from math, CS, and data-science texts: theorems, assumptions, algorithms, datasets, metrics, hardware, and benchmark results. Use when parsing papers into machine-readable facts."
metadata: { "openclaw": { "emoji": "extract" } }
---

# ScienceCLAW Information Extraction

Extract structured information from technical texts including theorems, assumptions, algorithms, datasets, metrics, hardware settings, and benchmark results.

## When to Use

- Parsing a paper for key data points, equations, assumptions, or benchmark numbers
- Extracting methods, datasets, hyperparameters, hardware, or evaluation settings
- Building a structured database or knowledge graph from literature
- Comparing methods or results across papers in a machine-readable format
- Extracting metadata from papers, appendices, repo docs, or model cards

## When NOT to Use

- The user wants a narrative summary -- use `scienceclaw-summarization`
- The user needs to find and retrieve papers -- use `scienceclaw-retrieval`
- The user wants an explanatory answer -- use `scienceclaw-qa`
- The user needs multi-step reasoning or proof construction -- use `scienceclaw-reasoning`
- The user needs code-based analysis rather than extraction -- use `coding-agent`

## Entity Types by Domain

### Mathematics

| Entity Type | Examples | Common Formats |
|---|---|---|
| Theorem / Lemma | Hahn-Banach theorem, Lemma 3.2 | Named results or numbered statements |
| Definition | convexity, sigma-algebra | Named definitions or numbered environments |
| Assumption | Lipschitz continuity, iid samples | Hypotheses and assumptions |
| Symbol | x_t, O(n log n), E[X] | Math notation |
| Equation | Bellman equation, KKT conditions | Display equations, labeled formulas |
| Bound | O(n^2), approximation ratio 1.5 | Asymptotic or quantitative bounds |

### Computer Science

| Entity Type | Examples | Common Formats |
|---|---|---|
| Algorithm | Adam optimizer, BERT, ResNet-50 | Named algorithms with versions |
| Dataset | ImageNet, MNIST, GLUE | Named datasets or benchmarks |
| Metric | F1 = 0.92, BLEU = 32.1 | Metric name plus value |
| Architecture | transformer, CNN, GAN | Architecture names |
| Hyperparameter | learning rate = 1e-4, batch size = 32 | Parameter name plus value |
| Framework/Library | PyTorch, TensorFlow, scikit-learn | Software names with versions |
| Hardware | A100 GPU, TPU v4 | Hardware specifications |

### Data Science / ML

| Entity Type | Examples | Common Formats |
|---|---|---|
| Data Split | train/validation/test, fold 1 | Split labels, percentages, sizes |
| Feature / Preprocessing | TF-IDF, normalization, PCA | Named steps and parameters |
| Model Variant | XGBoost depth=8, Llama-3-8B | Model family plus config |
| Evaluation Protocol | cross-validation, holdout, time split | Protocol name plus constraints |
| Seed / Run Config | seed=42, 5 runs | Integer seed, repeated trials |
| Artifact | notebook, model card, checkpoint | URL, path, or repository ref |

## Core Relation Types

| Relation | Description | Example |
|---|---|---|
| PROVES | Result proves another statement | (Lemma 2.1, PROVES, Theorem 1) |
| ASSUMES | Method depends on assumption | (Convergence proof, ASSUMES, strong convexity) |
| USES | Method or paper uses a tool, dataset, or theorem | (Method A, USES, CIFAR-10) |
| EVALUATED_ON | System evaluated on benchmark | (Model B, EVALUATED_ON, MMLU) |
| OUTPERFORMS | Method A outperforms B | (BERT, OUTPERFORMS, LSTM on GLUE) |
| DEPENDS_ON | Result depends on component or earlier result | (Theorem 4, DEPENDS_ON, Proposition 2) |
| ABLATES | Experiment removes or varies component | (Ablation C, ABLATES, retrieval module) |
| REPRODUCES | Artifact reproduces a reported result | (Notebook X, REPRODUCES, Table 2) |
| CONTRADICTS | Finding contradicts another | (Study A, CONTRADICTS, Study B) |
| SUPPORTS | Finding supports another | (Experiment, SUPPORTS, Claim) |

## Extraction Template

```yaml
metadata:
  title: [paper title]
  authors: [list]
  year: [year]
  venue: [venue]
  identifiers: [doi, arxiv, openreview]
methods:
  task: [task or theorem target]
  data_or_objects: [datasets, spaces, graphs, etc.]
  model_or_technique: [method or proof technique]
  settings:
    hyperparameters: [list]
    hardware: [list]
    evaluation_protocol: [list]
results:
  primary_claims: [list]
  metrics_or_bounds: [list]
  caveats: [list]
artifacts:
  code: [url or none]
  data: [url or none]
  checkpoints: [url or none]
```

## Zero-Hallucination Rule

All extracted entities, relations, and values must be traceable to real source text or tool output from this conversation. Preserve uncertainty instead of guessing missing fields.
