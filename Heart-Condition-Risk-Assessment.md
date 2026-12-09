# Heart Condition Risk Assessment

## Overview

An educational Python application that classifies user-entered lifestyle factors into low, medium or high heart-condition risk using a predefined risk table. It demonstrates structured problem solving and interactive programming rather than a trained machine learning model.

## Approach

- Collect and validate user inputs including age, gender, BMI category, smoking, alcohol consumption and physical activity.
- Use BMI category, smoking, alcohol consumption and physical activity to look up a risk category in a predefined matrix. Age and gender are collected but not used in the risk lookup.
- Save entered values and the resulting category in a CSV file.
- Generate visualisations using the collected records and test different inputs.

## Tools

Python, pandas and Matplotlib.

## Files and execution

- [Heart risk assessment notebook](heart_risk_assessment.ipynb)
- The risk matrix is defined in the notebook; no external input dataset is required. Running the interactive application can create `heart_condition_data.csv` locally.

## Limitations

This is an educational, rule-based demonstration, not a clinically validated diagnostic or prediction tool. Use fictional inputs for demonstrations and do not publish personal health records. No clinical performance claims are made.
