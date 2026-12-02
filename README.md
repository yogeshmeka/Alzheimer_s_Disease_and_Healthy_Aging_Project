# Alzheimer’s Disease and Healthy Aging

Classification study on CDC BRFSS cognitive health survey data, covering 284,142 records, and a post-mortem on why the original model did not work.

## Summary

The first version of this project reported near-perfect accuracy. It was wrong. The target variable had been included in the feature matrix, so the models were given the answer as an input. After removing it and rerunning, the honest result is that **the demographic and temporal features carry no predictive signal at all**, and every point of accuracy comes from a single column that the label was constructed from.

This README documents that, because a reproducible negative result is worth more than an unreproducible positive one.

## Data pipeline

| Stage | Records | Columns |
| --- | --- | --- |
| Raw BRFSS extract | 284,142 | 31 |
| After dropping identifiers and metadata | 284,142 | 13 |
| After filtering aggregate rows and unknown strata | 227,965 | 13 |

Missing `Data_Value` imputed with the per-question mean; confidence limits imputed with the column median. Split 159,575 train, 34,195 validation, 34,195 test, stratified.

Class balance: 58.4% negative, 41.6% positive. **Majority-class baseline: 58.41%.**

## Results

All figures are validation accuracy against a 58.41% baseline.

| Model | All features | `Data_Value` alone | Without `Data_Value` |
| --- | --- | --- | --- |
| Logistic Regression | 82.95% | 83.04% | 58.41% |
| Decision Tree (depth 2) | 85.47% | 85.47% | 58.41% |
| Random Forest (depth 2) | 85.47% | 85.47% | 58.41% |
| KNN (k=5) | 89.81% | 89.82% | 55.65% |

## What those three columns mean

**Column 2 and column 3 are identical.** Adding age group, stratification and both year fields to `Data_Value` changes accuracy by less than a tenth of a percentage point. Those four features contribute nothing.

**Column 4 collapses to the baseline.** Without `Data_Value`, logistic regression, the decision tree and the random forest all stop discriminating entirely and simply predict the majority class, with an F1 of 0.000 on the positive class. KNN manages 55.65%, which is worse than guessing the majority.

## Why

The target was engineered like this:

```python
df['Alzheimers'] = np.where(
    df['Topic'].isin(set1) & (df['Data_Value'] > 39.740172)
    & (df['High_Confidence_Limit'] > df['Low_Confidence_Limit']), 'Yes', ...)
```

The label is a deterministic function of `Topic`, `Data_Value` and the two confidence limits. `Data_Value` was then used as a feature. So the model is not predicting Alzheimer’s risk; it is partially rediscovering a threshold rule that was applied to build the label in the first place. It recovers roughly 85% of that rule rather than 100% because the other two inputs to the rule, topic membership and the confidence-limit comparison, were not given to it.

This is circular labelling. No amount of model tuning fixes it.

## What this project does demonstrate

- Cleaning a 284,000-row, 31-column public health extract down to a usable 227,965-row modelling set
- Group-wise imputation, stratified splitting and systematic model comparison
- Auditing a result that looked good, finding the cause, and reporting it

## What a valid version would look like

1. Define the target from an external clinical indicator rather than deriving it from a feature.
2. Or reframe it as a regression: predict `Data_Value` for cognitive-decline topics from demographics and geography, which is a real and answerable question.
3. Hold out a topic or a survey year entirely, so generalisation is tested rather than assumed.
4. Report precision, recall and F1 against the baseline, never accuracy alone.

## Files

| File | Contents |
| --- | --- |
| `Final.ipynb` | Cleaning, EDA and modelling notebook |
| `Alzheimer’s Prediction-2.pdf` | Written report |
| `Alzheimer’s Prediction-2.pptx` | Presentation deck |
| `Team 8 Notes.pdf` | Working notes |

The BRFSS source file is not committed here because of its size. It is published by the CDC.

## Tech

Python, pandas, NumPy, scikit-learn, Matplotlib, Seaborn, Jupyter.
