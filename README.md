# Alzheimer’s Disease and Healthy Aging

Classification study predicting Alzheimer’s indicators from CDC cognitive health survey data, comparing five algorithms.

> **Status: results being regenerated.** A review of this notebook found that the target variable was included in the feature matrix, which invalidates the accuracy figures originally reported here. The cause and fix are documented below. Corrected results will replace this notice once the models are rerun. The analysis and data work stand; the scores do not.

## Objective

Identify which cognitive and demographic indicators are associated with Alzheimer’s disease, and test whether those indicators support early prediction.

## Data

**Source:** Behavioral Risk Factor Surveillance System (BRFSS), Centers for Disease Control and Prevention.

| Stage | Records | Columns |
| --- | --- | --- |
| Raw | 284,142 | 31 |
| After cleaning and filtering | 227,965 | 14 |

After class balancing, the modelling set was split 159,575 train, 34,195 validation and 34,195 test.

## Method

1. Cleaned the BRFSS extract, dropping columns with high missingness and filtering to relevant strata.
2. Derived a binary `Alzheimers` target.
3. Label-encoded the categorical fields.
4. Balanced the classes before splitting.
5. Trained and compared Logistic Regression, Decision Tree, Random Forest, K-Nearest Neighbors and Support Vector Classifier.

## The leakage issue

The feature list passed to the models was:

```python
selected_features = ['Alzheimers', 'Data_Value', 'AgeGroup', 'YearStart', 'Stratification2', 'YearEnd']
X = balanced_df[selected_features]
y = balanced_df['Alzheimers']
```

`Alzheimers` is both an input feature and the prediction target, so every model received the answer as an input. The signature was a depth-2 decision tree producing a perfect confusion matrix across 34,195 validation records, which does not happen on real data.

A second defect compounded it: an encoding step overwrote the `Topic` column with an encoded copy of the target, placing a duplicate label in the dataframe.

The fix is to drop the target from the feature list, correct the encoding lines, and rerun. Accuracy is expected to fall substantially, which is the correct outcome.

## Files

| File | Contents |
| --- | --- |
| `Final.ipynb` | Analysis and modelling notebook |
| `Alzheimer’s Prediction-2.pdf` | Written report |
| `Alzheimer’s Prediction-2.pptx` | Presentation deck |
| `Team 8 Notes.pdf` | Working notes |

## Tech

Python, pandas, NumPy, scikit-learn, Matplotlib, Seaborn, Jupyter.
