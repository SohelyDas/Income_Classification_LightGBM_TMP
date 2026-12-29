
# Key Findings

- Original dataset records: 32,561
- Cleaned dataset records: 32,561
- Training records: 26,048
- Testing records: 6,513
- Higher-income class proportion: 24.08%

## Model Performance

- Selected model: Grid Search LightGBM
- Accuracy: 87.89%
- Precision: 79.31%
- Recall: 67.22%
- F1 Score: 0.7276
- ROC-AUC: 0.9310
- Average Precision: 0.8369
- Test ROC-AUC change versus baseline: +0.0013

## Most Important Predictive Features

marital_status_Married-civ-spouse, capital_gain, education_num, age, capital_loss

## Interpretation

LightGBM captures nonlinear relationships within census-derived
socioeconomic variables. Feature importance and SHAP provide
additional insights into the model's predictions.

These relationships represent predictive associations rather
than causal evidence. Results should be interpreted in light
of historical data limitations and potential demographic bias.
