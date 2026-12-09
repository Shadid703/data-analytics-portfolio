# CloudCore Revenue Forecasting

## Overview

An exploratory business analytics project that uses historical sales data to model revenue by region and product, examine regional growth and compare product performance.

## Approach

- Sort sales records by region, product, year and quarter; construct lag and moving-average features.
- Encode categorical variables and train a gradient boosting regressor.
- Compare actual and predicted revenue using MAE and R².
- Visualise regional revenue and growth and summarise product-level performance.

## Recorded results

The original notebook reports MAE of AUD 4,205.89 and R² of 0.9842. These are retained historical outputs, not independently reproduced results.

## Limitations and next steps

The rolling revenue feature includes current-period revenue (the target), creating target leakage. The random train/test split is also unsuitable for establishing future-period forecasting performance. Shift the rolling feature before calculation and use chronological validation before interpreting model performance. The notebook's percentage labelled forecast accuracy is a relative-error-derived score, not a standard accuracy metric; regional bias is not formally established.

## Tools

Python, pandas, NumPy, scikit-learn, Matplotlib, Seaborn.

## Files and execution

- [Revenue forecasting notebook](revenue_forecasting.ipynb)
- Required input: `cloudcore-sales-data.csv` (not supplied). Place an authorised copy beside the notebook before running it.

The notebook generates revenue prediction and regional performance charts. Do not publish source data without permission.
