# Vegetation Condition Monitoring

## Overview

A supervised machine learning project that explores vegetation condition classification using labelled data retrieved from a SQLite database.

## Approach

- Retrieve training and test tables using SQLite and pandas.
- Inspect missing values, duplicates and attribute types; scale numerical features and encode categorical features.
- Apply principal component analysis (PCA) and SMOTE to address class imbalance.
- Compare k-nearest neighbours, decision tree, Gaussian naive Bayes and random forest using grid search and stratified cross-validation.
- Evaluate on a held-out validation set using accuracy, precision, recall, F1-scores and confusion matrices; export predictions from the two selected models.

## Limitations and next steps

The supplied notebook has no saved evaluation outputs, and its database is missing. Model scores and the best-performing classifier therefore cannot be verified. For stronger cross-validation, fit preprocessing and SMOTE separately within each training fold using a pipeline. The current dummy-data fallback does not match the later expected target column (`class`); the original database is required for the intended workflow.

## Tools

Python, pandas, NumPy, SQLite, scikit-learn, imbalanced-learn, Matplotlib, Seaborn.

## Files and execution

- [Vegetation classification notebook](vegetation_classification.ipynb)
- Required input: `Assignment2025S2.sqlite` with `train` and `test` tables (not supplied). Place an authorised copy beside the notebook before running it.
