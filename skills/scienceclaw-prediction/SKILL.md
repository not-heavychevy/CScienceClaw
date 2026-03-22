---
name: scienceclaw-prediction
description: "Predict technical properties, trends, or outcomes in mathematics, computer science, and data science. Use when the user asks for model-based estimation, forecasting, or expected behavior under stated assumptions."
metadata: { "openclaw": { "emoji": "predict" } }
---

# Scientific Prediction Skill

Predict technical properties, trends, and outcomes in mathematics, computer science, and data science.

## When to Use

- Forecasting a time series or experiment outcome
- Estimating model performance under a specified setup
- Predicting scaling behavior, error trends, or runtime
- Projecting what happens if a hyperparameter, dataset size, or resource budget changes

## When NOT to Use

- Looking up known properties -- use `literature-search`
- Running actual computations -- use `coding-agent`
- Verifying existing predictions -- use `scienceclaw-verification`
- Real-time monitoring or alerts

## Prediction Categories

- **Trend analysis**: time-series extrapolation with uncertainty
- **Performance estimation**: expected metric or runtime under fixed assumptions
- **Scaling prediction**: sample, model, or compute scaling
- **Counterfactual estimation**: predicted effect of changing one design variable

## Required Output

```text
Prediction: [value or range]
Confidence Interval: [lower - upper]
Method: [approach used]
Key Assumptions: [list]
Uncertainty Sources: [list]
Validation Plan: [how to test]
Caveats: [known limitations]
```

## Guidelines

1. Quantify uncertainty.
2. State assumptions explicitly.
3. Distinguish interpolation from extrapolation.
4. Recommend a validation procedure.
5. Flag low-confidence predictions clearly.
