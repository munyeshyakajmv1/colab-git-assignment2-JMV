California Housing: Clustering and Dimensionality Reduction
Project Overview

This project applies unsupervised machine learning techniques to the California Housing dataset using Python and Scikit-Learn.

The objective is to identify hidden patterns within California housing data using:

K-Means Clustering
Agglomerative (Hierarchical) Clustering
Principal Component Analysis (PCA)
The project also evaluates clustering quality using silhouette scores and visualizes the results in two dimensions.

Dataset
Source: Scikit-Learn California Housing Dataset

Features:

MedInc
HouseAge
AveRooms
AveBedrms
Population
AveOccup
Latitude
Longitude
Target Variable:

MedHouseVal
Note: The target variable was excluded from clustering and used only for interpretation purposes.

Technologies Used
Python
Pandas
NumPy
Matplotlib
Seaborn
Scikit-Learn
Google Colab
Project Workflow
Load California Housing dataset.
Perform data inspection and preprocessing.
Standardize numerical features.
Apply K-Means clustering.
Apply Agglomerative clustering.
Evaluate models using Silhouette Score.
Perform PCA dimensionality reduction.
Visualize clusters.
Interpret clustering results.
Recommend deployment and monitoring strategies.
Results
Algorithm	Clusters	Silhouette Score
K-Means		2		0.3344
Agglomerative Clustering 2	0.3021
Best Performing Model: K-Means

How to Run
Clone the repository.
git clone colab-git-assignment2-JMV/Assignment_9_UL_JMV.ipynb at main · munyeshyakajmv1/colab-git-assignment2-JMV

Open the notebook in Google Colab.

Install required libraries if needed.

Author

Jean Marie Vianney Munyeshyaka

Data Analytics and Artificial Intelligence Willis College
