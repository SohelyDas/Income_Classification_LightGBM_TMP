
# Income Classification Using LightGBM

The Manhattan Project — Data Science Masterclass

**Author:** Sohely Das

## Project Overview

This project develops a supervised binary classification model
using LightGBM to predict whether annual income exceeds $50,000
based on U.S. Adult Census data.

## Dataset

- Original records: 32,561
- Cleaned records: 32,561
- Target classes: <=50K and >50K
- Training and testing split: 80:20

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- LightGBM
- SHAP
- Google Colab

## Methodology

1. Data understanding and exploratory analysis.
2. Missing value handling.
3. Feature selection and categorical encoding.
4. Leakage-aware preprocessing pipeline.
5. Baseline LightGBM classification.
6. Five-fold stratified cross-validation.
7. Randomized Search hyperparameter tuning.
8. Focused Grid Search optimization.
9. Model evaluation and comparison.
10. Feature importance and SHAP explainability.
11. Demographic subgroup evaluation.

## Model Results

| Metric | Score |
|---|---:|
| Selected Model | Grid Search LightGBM |
| Accuracy | 87.89% |
| Precision | 79.31% |
| Recall | 67.22% |
| F1 Score | 0.7276 |
| ROC-AUC | 0.9310 |
| Average Precision | 0.8369 |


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


## Business Recommendations

- Support research into workforce development needs.
- Investigate educational and occupational income disparities.
- Monitor demographic differences in model performance.
- Validate findings using more recent socioeconomic data.

## Limitations

The dataset contains historical census observations.
Predictive associations do not establish causation.
The model is intended for educational and aggregate research,
not automated decisions about individuals.

## How to Run

1. Open Income_Classification_LightGBM.ipynb in Google Colab.
2. Install the dependencies.
3. Upload the original dataset.
4. Run all notebook cells sequentially.

## Author

Sohely Das

B.Tech in Computer Science and Engineering

Government College of Engineering and Ceramic Technology, Kolkata

GitHub: https://github.com/SohelyDas
