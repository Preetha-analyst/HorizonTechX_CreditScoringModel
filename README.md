Credit Scoring Model Using Machine Learning

Project Overview

This project aims to predict whether a customer is creditworthy based on their financial history and loan-related information. Credit scoring helps banks and financial institutions assess loan risk and make informed lending decisions.

The model analyzes customer data such as income, loan amount, interest rate, employment history, credit history, and loan-related attributes to classify customers into risk categories.

---

Objective

To build a Machine Learning model that predicts customer credit risk using historical financial data and evaluates performance using standard classification metrics.

---

Dataset

Dataset Used: Credit Risk Dataset

Features Used:

- person_age
- person_income
- person_home_ownership
- person_emp_length
- loan_intent
- loan_grade
- loan_amnt
- loan_int_rate
- loan_percent_income
- cb_person_default_on_file
- cb_person_cred_hist_length

Target Variable:

- loan_status
  - 0 = Low Risk
  - 1 = High Risk

---

Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-Learn

---

Machine Learning Algorithm

Random Forest Classifier

The Random Forest algorithm was selected because it provides high accuracy, handles complex relationships between variables, and offers feature importance analysis.

---

Data Preprocessing

- Removed missing values
- Encoded categorical variables using Label Encoding
- Split dataset into training and testing sets
- Trained Random Forest model

---

Evaluation Metrics

The model was evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC Score

---

Results

Model Performance

Metric| Score
Accuracy| 0.9275
Precision| 0.9651
Recall| 0.6906
F1-Score| 0.8051
ROC-AUC| 0.8418

Classification Report

Class| Precision| Recall| F1-Score
Low Risk (0)| 0.92| 0.99| 0.96
High Risk (1)| 0.97| 0.69| 0.81

Confusion Matrix

[[4456, 31],
[384, 857]]

---

Feature Importance

Top Features Influencing Credit Risk Prediction:

1. loan_percent_income (23.31%)
2. person_income (13.63%)
3. loan_int_rate (12.57%)
4. loan_grade (10.88%)
5. person_home_ownership (9.95%)

The feature importance graph indicates that the ratio of loan amount to income is the most significant factor affecting credit risk prediction.

---

Conclusion

The Credit Scoring Model successfully predicts customer creditworthiness using financial and loan-related information. The Random Forest Classifier achieved an accuracy of 92.75%, demonstrating strong predictive performance.

This project highlights the application of Machine Learning in financial risk assessment and credit decision-making systems.

---

Future Scope

- Implement XGBoost for performance comparison
- Deploy the model using Flask or FastAPI
- Build a web-based credit scoring dashboard
- Integrate real-time customer data for predictions

---

Author

Preetha S

Machine Learning Internship Project

Horizon TechX

# HorizonTechX_CreditScoringModel
