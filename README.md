# Loan Default Prediction: Fairness and Explainability

## Student
Ali Raza

## Project Overview
This project predicts loan default using `bank-loan.csv`. It includes data cleaning, EDA, feature engineering, Random Forest model training, evaluation, SHAP explainability, fairness analysis across age groups, and ethical recommendations.

## Dataset
The dataset contains borrower attributes including age, education, employment years, address duration, income, debt-to-income ratio, credit debt, other debt, and default status.

## Files Included
- `Loan_Default_Fairness_SHAP_Ali_Raza_executed.ipynb`
- `Loan_Default_Fairness_SHAP_Report_Ali_Raza.pdf`
- `Loan_Default_Fairness_SHAP_Report_Ali_Raza.docx`
- `bank-loan.csv`
- `README.md`
- Chart outputs and CSV result files

## How to Run in Google Colab
1. Upload the notebook and `bank-loan.csv` to Google Colab.
2. Run all cells from top to bottom.
3. If SHAP is missing, run `!pip install shap` and rerun the SHAP cells.

## Model Results
Accuracy: 0.800  
Precision: 0.587  
Recall: 0.804  
F1-score: 0.679

## Key Techniques
- Data cleaning and missing value handling
- Feature engineering
- StandardScaler normalization
- Random Forest classifier
- Confusion matrix and classification report
- Feature importance
- SHAP global and local explanations
- Fairness metrics by age group

## Ethical Recommendations
The model should be used with human oversight, fairness monitoring, transparent documentation, and privacy safeguards. It should support lending decisions rather than replace human review.
