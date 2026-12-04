Loan Default Prediction Using Machine Learning
Overview
This project develops a machine learning solution for predicting loan defaults using customer demographic and financial information. A Random Forest classifier was implemented to identify borrowers at risk of default, while SHAP and Fairlearn were used to evaluate explainability and fairness.

Dataset
The Bank Loan dataset contains customer financial and demographic information including:

Age
Education Level
Employment Length
Address Duration
Income
Debt-to-Income Ratio
Credit Debt
Other Debt
Target Variable:

default
1 = Default
0 = No Default
Project Workflow
Task 1: Data Analysis and Cleaning
Exploratory Data Analysis (EDA)
Summary Statistics
Correlation Analysis
Missing Value Handling
Task 2: Feature Engineering
New features created:

Total Debt
Debt Burden
Employment Stability
Feature scaling was applied using StandardScaler.

Task 3: Model Building and Evaluation
Algorithm:

Random Forest Classifier
Evaluation Metrics:

Accuracy
Confusion Matrix
Precision
Recall
F1-Score
Model Accuracy:

82.86%
Task 4: Explainability and Fairness Analysis
Explainability:

SHAP Summary Plot
SHAP Waterfall Plot
Fairness:

MetricFrame Analysis
Selection Rate
False Positive Rate
True Positive Rate
Sensitive Attribute:

Age Group
Task 5: Ethical Considerations
Fairness Assessment
Privacy Protection
Model Transparency
Ethical AI Recommendations
Technologies Used
Python
Pandas
NumPy
Scikit-Learn
SHAP
Fairlearn
Matplotlib
Seaborn
Google Colab
Repository Structure
Assignment15/
│
├── Assignment15_Loan_Default.ipynb
├── Assignment15_Ethical_Report.pdf
├── README.md

Author
Jean Marie Vianney Munyeshyaka

Diploma in Data Analytics & Artificial Intelligence

Willis College