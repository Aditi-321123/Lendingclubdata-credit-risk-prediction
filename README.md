# Lending Club Credit Risk Prediction

A complete credit-risk modelling project using Lending Club loan data.

## What this repository includes

The notebook preserves the full original workflow:

- Target definition and stratified sampling
- Chronological sorting and out-of-time splitting
- Numerical, categorical, and date-variable EDA
- Missing-value analysis
- Identifier, date, and high-missing-variable removal
- Low-variance filtering
- High-cardinality analysis
- Information Value analysis
- Correlation-based reduction
- VIF-based multicollinearity analysis
- XGBoost feature-importance analysis
- Variable treatment and outlier handling
- Train, validation, and OOT modelling
- Hyperparameter-tuning experiments
- Final feature refinement and dataset export

## Dataset

This project uses the Lending Club loan dataset from Kaggle.

The raw dataset is not included in this repository because of its size.

```text
data/loan.csv
```

## Main notebook

```text
LendingClub_Credit_Risk_Complete.ipynb
```

## Note

The notebook keeps exploratory and alternative modelling cells to demonstrate the complete reasoning and variable-reduction process.
