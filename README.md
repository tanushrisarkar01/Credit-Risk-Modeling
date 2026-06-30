# Credit Risk Modeling using Machine Learning

## Project Overview
This project predicts whether a loan applicant is a **High Risk** or **Low Risk** customer using the German Credit Dataset. The project follows a banking-domain workflow for creditworthiness assessment and includes class imbalance handling using **SMOTE**, multiple classification models, and explainability using **SHAP**.

## Objective
To help a bank assess the credit risk of loan applicants and identify customers who may be more likely to become bad credit risks.

## Dataset
- Dataset: German Credit Dataset
- Source: UCI German Credit Data converted into a readable CSV format
- Records: 1000 applicants
- Features: 20 applicant and loan-related attributes
- Target: `kredit`
  - `1` = Good Credit
  - `0` = Bad Credit

For modeling, the target was converted into:
- `Risk_Label = 1` for Bad Credit / High Risk
- `Risk_Label = 0` for Good Credit / Low Risk

## Techniques Used
- Data cleaning and preprocessing
- Exploratory Data Analysis
- One-Hot Encoding
- Feature scaling
- SMOTE for class imbalance handling
- Logistic Regression
- Decision Tree
- Random Forest
- ROC-AUC evaluation
- Feature importance
- SHAP explainability

## Model Results
| Model | Accuracy | Precision | Recall | F1 Score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Random Forest | 0.735 | 0.566 | 0.500 | 0.531 | 0.773 |
| Logistic Regression | 0.665 | 0.455 | 0.583 | 0.511 | 0.734 |
| Decision Tree | 0.650 | 0.443 | 0.650 | 0.527 | 0.668 |

## Best Model
The best model based on ROC-AUC is **Random Forest**.

## Business Insights
- Credit amount, account status, credit duration, and age are important indicators of credit risk.
- SMOTE helps improve the model's ability to detect high-risk applicants.
- SHAP explainability makes the model more transparent for banking decision-making.
- The model can support loan screening, risk monitoring, and credit policy decisions.

## Project Structure
```text
Credit-Risk-Modeling/
├── data/
│   └── german_credit_data.csv
├── images/
├── notebooks/
│   └── Credit_Risk_Modeling.ipynb
├── Credit_Risk_Project_Report.pdf
├── feature_importance.csv
├── model_results.csv
├── project_summary.json
├── README.md
├── report.md
└── requirements.txt
```

## How to Run
1. Install dependencies:
```bash
pip install -r requirements.txt
```

2. Open the notebook:
```text
notebooks/Credit_Risk_Modeling.ipynb
```

3. Run all cells.

## Author
Internship Project Submission
