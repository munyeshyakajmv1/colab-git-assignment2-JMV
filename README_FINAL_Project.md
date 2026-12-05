# Heart Disease Prediction Using Machine Learning

**Course:** Data Analytics & Artificial Intelligence\
**Project:** Final Project -- Heart Disease Prediction\
**Author:** Jean Marie Vianney Munyeshyaka\
**Date:** 05 December 2026

## 1. Project Overview

This project applies supervised machine learning to a heart disease
classification problem. It uses demographic and clinical attributes to
predict the class recorded in the dataset's `target` column.

The project demonstrates an end-to-end machine learning workflow,
including:

-   Dataset loading and inspection
-   Exploratory Data Analysis (EDA)
-   Feature and target separation
-   Feature scaling
-   Random Forest and Support Vector Machine (SVM) model development
-   Five-fold cross-validation
-   Random Forest hyperparameter tuning with `GridSearchCV`
-   Model comparison and evaluation
-   An interactive prediction prototype in Google Colab using
    `ipywidgets`
-   Random Forest feature-importance analysis

> **Important:** This is an educational machine-learning project, not a
> medical diagnostic tool. Predictions must not be used to diagnose,
> treat, or make decisions about an individual's health.

## 2. Dataset

The notebook loads the CSV dataset from this public GitHub URL:

`https://raw.githubusercontent.com/dileep-lingamallu/Heart-Disease-Prediction-Dataset/main/heart.csv`

The inspected dataset contains **1,025 records and 14 columns**: 13
input features and one target column. The notebook's initial inspection
reported no missing values.

### Input features

  Feature      Description in the dataset
  ------------ -------------------------------------
  `age`        Age
  `sex`        Sex-coded variable
  `cp`         Chest pain type
  `trestbps`   Resting blood pressure
  `chol`       Cholesterol
  `fbs`        Fasting blood sugar indicator
  `restecg`    Resting electrocardiographic result
  `thalach`    Maximum heart rate
  `exang`      Exercise-induced angina indicator
  `oldpeak`    ST depression
  `slope`      Slope variable
  `ca`         Number of major vessels
  `thal`       Thalassemia-related category
  `target`     Target class

The feature names and encoded values are used as provided in the
dataset. Refer to the dataset documentation/source for detailed clinical
definitions and coding.

## 3. Models and Methodology

Two classification algorithms were developed and compared:

1.  **Random Forest Classifier**
2.  **Support Vector Machine (SVM)**

The notebook applies `StandardScaler`, then creates an 80/20 train-test
split using `random_state=42`. This produced 820 training records and
205 testing records.

Five-fold cross-validation was also performed. `GridSearchCV` was used
to tune the Random Forest model with the following search space:

-   `n_estimators`: 100, 200, 300
-   `max_depth`: 5, 10, 15
-   `min_samples_split`: 2, 5

The best parameters reported by the notebook were:

``` python
{
    "max_depth": 10,
    "min_samples_split": 2,
    "n_estimators": 200
}
```

## 4. Results

### Holdout test accuracy

  Model                            Test accuracy
  ------------------------------ ---------------
  Random Forest                       **98.54%**
  Support Vector Machine (SVM)        **88.78%**

Random Forest achieved the higher accuracy on the notebook's reported
holdout test split.

### Cross-validation and tuning results

  Evaluation                                        Reported result
  ----------------------------------------------- -----------------
  Random Forest baseline five-fold CV mean                   99.71%
  SVM five-fold CV mean                                      92.20%
  Best Random Forest `GridSearchCV` score                    98.17%
  Optimized Random Forest holdout test accuracy              98.54%

The baseline cross-validation mean and the tuned GridSearchCV score are
separate results from different evaluation procedures; they should not
be treated as directly interchangeable.

### Most important Random Forest features

The notebook's feature-importance analysis reported the following
leading variables:

  Feature        Importance
  ------------ ------------
  `cp`               0.1380
  `ca`               0.1262
  `thal`             0.1230
  `thalach`          0.1162
  `oldpeak`          0.1138
  `age`              0.0790
  `chol`             0.0766
  `trestbps`         0.0697
  `exang`            0.0554
  `slope`            0.0444

Feature importance describes how the fitted Random Forest used the
variables. It does not establish causation or prove that a feature is
medically important.

## 5. Visualizations

The notebook includes visual analysis and model-evaluation graphics,
including:

-   Heart disease target-class distribution
-   Feature correlation heatmap
-   Chest pain type compared with the target class
-   Random Forest confusion matrix
-   SVM confusion matrix
-   Classification reports
-   Model accuracy comparison
-   Random Forest feature-importance analysis

These visualizations support interpretation of the dataset and the
models' reported performance.

## 6. Interactive Prototype

An interactive prediction prototype was implemented in Google Colab
using `ipywidgets`.

The interface allows a user to enter:

-   Age
-   Resting blood pressure
-   Cholesterol

The notebook assigns fixed example values to the remaining ten model
features before generating a prediction with the optimized Random Forest
model.

**This is a demonstration interface only.** It does not collect all 13
input features from the user and must not be treated as a complete
patient assessment application.

## 7. Limitations and Responsible Use

The project has several limitations:

-   The dataset contains 1,025 records and may not represent diverse
    real-world patient populations.
-   Only the 13 available predictor variables are included.
-   The notebook applies feature scaling to the full feature dataset
    before the train-test split and cross-validation. This creates a
    risk of data leakage and may make evaluation results optimistic.
-   The notebook does not report independent external validation.
-   The interactive prototype asks for only three values and fills the
    remaining features with fixed example values.
-   High scores on this dataset do not demonstrate clinical safety,
    reliability, or readiness.

The model is an academic prototype and must not replace medical
professionals or established diagnostic procedures.

## 8. Future Improvements

Recommended next steps include:

1.  Put preprocessing and the classifier into a Scikit-learn `Pipeline`
    so scaling is fitted only on each training fold.
2.  Check for duplicate records and investigate dataset quality.
3.  Use stratified evaluation and an independent external dataset.
4.  Report additional metrics such as ROC-AUC, precision, recall,
    F1-score, confusion matrices, and calibration.
5.  Expand the interface to collect and validate all required model
    features.
6.  Evaluate additional algorithms using the same leakage-free
    methodology.
7.  Consider a web application using Streamlit, Flask, or Django only
    after appropriate privacy, security, governance, and clinical
    oversight are addressed.

## 9. Repository Structure

A suggested GitHub repository structure is:

``` text
heart-disease-prediction/
│
├── README.md
├── Final_Project_Heart_Disease_JMV.ipynb
├── Heart_Disease_Prediction_Final_Report.pdf
└── Heart_Disease_Prediction_Final_Report.docx
```

Upload the actual `.ipynb` notebook if available. The PDF report is a
readable project record, but it is not a substitute for the executable
notebook.

## 10. How to Run the Project

1.  Open the notebook in Google Colab.
2.  Ensure the runtime has internet access so the CSV dataset can be
    loaded from the source URL.
3.  Run the notebook cells in order, from imports and dataset loading
    through evaluation and deployment.
4.  If running locally, install the required Python packages:

``` bash
pip install pandas numpy matplotlib seaborn scikit-learn ipywidgets
```

5.  Review the notebook outputs and visualizations. Results may vary if
    the dataset, package versions, random seeds, or code are changed.

## 11. Conclusion

This project demonstrates an end-to-end educational application of
machine learning to a heart disease classification dataset. On the
reported holdout test set, Random Forest achieved 98.54% accuracy,
compared with 88.78% for SVM. The project also applied cross-validation,
hyperparameter tuning, feature-importance analysis, and an interactive
Google Colab prototype.

The results are promising for an academic exercise, but the
preprocessing leakage risk, limited dataset, and absence of external
validation mean that further work is required before any real-world
application could be considered.

------------------------------------------------------------------------

**Disclaimer:** This repository is for educational purposes only. It
does not provide medical advice, diagnosis, or treatment
recommendations.
