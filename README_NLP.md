Amazon Alexa Customer Review Sentiment Analysis
Project Overview
This project applies Natural Language Processing (NLP) and Machine Learning techniques to analyze Amazon Alexa customer reviews and classify them as positive or negative sentiments.

The project demonstrates the complete sentiment analysis workflow, including data preprocessing, feature engineering, traditional machine learning models, and transformer-based sentiment analysis using BERT.

Dataset
Dataset: Amazon Alexa Reviews Dataset

Source: https://github.com/sharmaroshan/Amazon-Alexa-Reviews

The dataset contains customer reviews of Amazon Alexa products with the following features:

Rating
Date
Product Variation
Verified Reviews
Feedback (Target Variable)
Target Variable:

1 = Positive Review
0 = Negative Review
Dataset Size:

3,150 customer reviews
Project Objectives
Preprocess customer review data
Perform text vectorization using NLP techniques
Implement Bag of Words (BoW)
Implement TF-IDF Vectorization
Generate Word Embeddings using Word2Vec
Visualize Word Embeddings using PCA
Train and compare traditional machine learning models
Perform sentiment analysis using BERT
Evaluate model performance using multiple metrics
Technologies Used
Python
Pandas
NumPy
Matplotlib
Seaborn
Scikit-Learn
Gensim
Transformers (Hugging Face)
Google Colab
Machine Learning Models
Traditional Models
Logistic Regression
Support Vector Machine (SVM)
Large Language Model
BERT (Transformer-Based Sentiment Analysis)
Evaluation Metrics
The models were evaluated using:

Accuracy
Precision
Recall
F1-Score
Confusion Matrix
ROC Curve
ROC-AUC Score
Logistic Regression Results
Metric	Score
Accuracy	94.29%
Precision	94.73%
Recall	99.31%
F1 Score	96.96%
ROC-AUC	95.1%
Repository Structure
Assignment10/
│
├── Assignment10_NLP_JMV.ipynb
├── Assignment10_Report.pdf
├── README.md
└── images/
How to Run
Open the notebook in Google Colab.
Run all cells in sequential order.
Install required packages when prompted.
Review the generated visualizations and performance metrics.
Export the notebook or report to PDF format.
Deployment Strategy
The final sentiment analysis model can be deployed through a REST API using Flask or FastAPI. Incoming reviews can be automatically preprocessed and analyzed to predict customer sentiment. Continuous monitoring should include tracking model accuracy, data drift, and prediction performance over time.

Author
Jean Marie Vianney Munyeshyaka

Data Analytics and Artificial Intelligence

Willis College
