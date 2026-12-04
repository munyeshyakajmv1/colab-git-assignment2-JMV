Assignment 14: Ethical AI Analysis and Explainability
Project Overview
This project investigates fairness and explainability in machine learning using the Titanic dataset. A Logistic Regression model is trained to predict passenger survival, and Fairlearn is used to evaluate fairness across gender groups. SHAP and LIME are applied to provide global and local explanations of model predictions.

The project demonstrates how ethical AI practices can improve transparency, accountability, and trust in machine learning systems.

Dataset
Titanic Dataset
The Titanic dataset contains passenger information including:

Sex
Age
Fare
Passenger Class (Pclass)
Number of Siblings/Spouses Aboard (SibSp)
Number of Parents/Children Aboard (Parch)
Target Variable
Survived
0 = Did Not Survive
1 = Survived
Sensitive Attribute
Sex (Male/Female)
This attribute was used for fairness analysis.

Technologies Used
Python
Google Colab
Scikit-Learn
Fairlearn
SHAP
LIME
Pandas
NumPy
Matplotlib
Seaborn
Project Workflow
Data Loading and Preprocessing
Logistic Regression Training
Model Evaluation
Fairness Analysis using Fairlearn
Explainability Analysis using SHAP
Local Interpretation using LIME
Ethical Assessment and Recommendations
Model Performance
Accuracy
79.72%

Confusion Matrix
Actual	Predicted 0	Predicted 1
0	70		15
1	14		44
Classification Metrics
Metric		Class 0	Class 1
Precision	0.83	0.75
Recall		0.82	0.76
F1-Score	0.83	0.75
Fairness Analysis
Metrics computed:

Accuracy
Selection Rate
False Positive Rate
True Positive Rate
Results revealed differences between male and female groups, indicating potential fairness concerns that should be considered before real-world deployment.

Explainability
SHAP
Used for global and local model explanations.

LIME
Used to explain individual predictions and identify important contributing features.

Repository Structure
Assignment14/
│
├── Assignment14_Ethical_AI.ipynb
├── Assignment14_Report.pdf
├── README.md
Author
Jean Marie Vianney Munyeshyaka

Diploma in Data Analytics & Artificial Intelligence

Willis College