# Credit Risk Modeling Project Report

## 1. Introduction
Credit risk modeling is an important banking task used to assess whether a loan applicant is likely to repay a loan or become a bad credit risk. This project uses the German Credit Dataset to predict applicant creditworthiness.

## 2. Dataset Description
The dataset contains 1000 loan applicant records and 20 input attributes. The target column is `kredit`, where 1 represents good credit and 0 represents bad credit.

## 3. Methodology
The workflow includes data cleaning, exploratory data analysis, feature preprocessing, class imbalance treatment using SMOTE, model training, model evaluation, and explainability using SHAP.

## 4. Models Used
- Logistic Regression
- Decision Tree
- Random Forest

## 5. Evaluation Metrics
The models were evaluated using Accuracy, Precision, Recall, F1 Score, and ROC-AUC. In banking risk modeling, recall for high-risk applicants is important because missing risky applicants can lead to financial loss.

## 6. Model Results

| Model               |   Accuracy |   Precision |   Recall |   F1 Score |   ROC-AUC |
|:--------------------|-----------:|------------:|---------:|-----------:|----------:|
| Random Forest       |      0.735 |    0.566038 | 0.5      |   0.530973 |  0.772619 |
| Logistic Regression |      0.665 |    0.454545 | 0.583333 |   0.510949 |  0.734286 |
| Decision Tree       |      0.65  |    0.443182 | 0.65     |   0.527027 |  0.667738 |

## 7. Best Model
The best performing model based on ROC-AUC was **Random Forest**.

## 8. Explainability
SHAP was used to explain the effect of features on model predictions. Feature importance was also extracted from the Random Forest model to identify the strongest risk drivers.

## 9. Business Insights
- Loan amount, loan duration, checking account status, and applicant age are key credit risk indicators.
- SMOTE helps reduce bias toward the majority class.
- Explainability improves trust in the model for banking use cases.

## 10. Conclusion
The project successfully builds a credit risk prediction pipeline for loan applicants. The model can help banks support credit screening and risk assessment decisions.
