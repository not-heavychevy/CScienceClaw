---
name: exploratory-data-analysis
description: Perform exploratory data analysis for data-science and scientific-computing files such as CSV, TSV, JSON, Parquet, Arrow, notebooks, arrays, and model outputs. Use when profiling data before modeling or reporting.
---

# Exploratory Data Analysis

Use this skill to profile datasets before modeling, benchmarking, or reporting.

## When to Use

- checking schema, missing values, and type consistency
- understanding distributions and outliers
- validating train/validation/test split integrity
- inspecting feature leakage risks
- profiling notebooks, experiment logs, or model outputs

## Core Workflow

1. Identify the file format and schema.
2. Measure row counts, column types, nulls, duplicates, and cardinality.
3. Profile target variables, class balance, and time coverage if applicable.
4. Check leakage risks, impossible values, and split contamination.
5. Produce a concise report with next-step recommendations.

## Preferred Formats

- tabular: CSV, TSV, Parquet, Arrow, Excel
- semi-structured: JSON, JSONL
- numeric arrays: NumPy, PyTorch tensors, checkpoints when inspectable
- notebooks and logs: Jupyter notebooks, experiment summaries, metrics files

## Output

- dataset summary
- data quality findings
- leakage and split risks
- suggested preprocessing or validation steps
