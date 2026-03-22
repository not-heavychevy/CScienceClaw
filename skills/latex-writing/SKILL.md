---
name: latex-writing
description: "Write and format LaTeX documents for mathematics, computer science, and data science venues. Use when the user asks for equations, tables, theorem environments, or venue-specific paper templates."
metadata: { "openclaw": { "emoji": "latex" } }
---

# LaTeX Academic Writing

Generate publication-ready LaTeX documents, equations, tables, and bibliography entries for math and CS venues.

## When to Use

- formatting a paper section in LaTeX
- writing equations, theorem environments, or pseudocode
- creating a BibTeX entry
- setting up a venue template such as IEEE, ACM, NeurIPS, or SIAM

## Core Packages

- `amsmath`, `amssymb`, `amsthm`, `mathtools`
- `booktabs`, `siunitx`
- `algorithm2e` or `algorithmicx`
- `graphicx`, `subcaption`
- `hyperref`, `cleveref`
- `natbib` or `biblatex`

## Template Targets

- `IEEEtran` for engineering and systems
- `acmart` for ACM venues
- `article` or venue class files for NeurIPS/ICML/ICLR
- theorem-heavy math templates with `amsthm`

## Writing Rules

- define notation before use
- keep theorem, lemma, and proof environments consistent
- align tables with the reported metrics and units
- keep bibliography style consistent with the venue
