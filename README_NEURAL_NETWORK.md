Neural Network Image Classification Using CIFAR-10
Project Overview
This project implements a Feedforward Neural Network (FNN) using TensorFlow/Keras to classify images from the CIFAR-10 dataset. The objective is to demonstrate the application of deep learning techniques for image classification and evaluate model performance using standard machine learning metrics.

Dataset
The CIFAR-10 dataset contains 60,000 color images (32×32 pixels) divided into 10 object categories:

Airplane
Automobile
Bird
Cat
Deer
Dog
Frog
Horse
Ship
Truck
The dataset consists of:

50,000 training images
10,000 testing images
Technologies Used
Python
TensorFlow / Keras
NumPy
Pandas
Matplotlib
Seaborn
Scikit-Learn
Google Colab
Project Workflow
1. Data Loading and Visualization
Loaded the CIFAR-10 dataset using TensorFlow/Keras.
Visualized sample images from each class.
2. Data Preprocessing
Normalized pixel values from 0–255 to 0–1.
Converted labels to one-hot encoded vectors.
Applied data augmentation including:
Rotation
Width shift
Height shift
Horizontal flips
3. Neural Network Development
The baseline model consists of:

Flatten Layer
Dense Layer (512 neurons, ReLU)
Dropout Layer (0.3)
Dense Layer (256 neurons, ReLU)
Dropout Layer (0.3)
Dense Output Layer (10 neurons, Softmax)
Total Parameters: 1,707,274

4. Model Training
Optimizer: Adam
Loss Function: Categorical Crossentropy
Batch Size: 64
Epochs: 15
5. Evaluation
The model was evaluated using:

Accuracy
Precision
Recall
F1-Score
Classification Report
Confusion Matrix
Results
Baseline Model Performance
Metric	Score
Accuracy	40.98%
Precision	41.19%
Recall	40.98%
F1-Score	39.24%
Best Performing Classes
Class	Recall
Ship	66%
Frog	63%
Automobile	54%
Areas for Improvement
The model struggled with visually similar animal classes such as:

Bird
Cat
Dog
Deer
This indicates the limitations of basic feedforward neural networks for complex image recognition tasks.

Model Improvement Experiment
A second neural network architecture was developed using:

Additional hidden layers
More neurons
RMSprop optimizer
Validation Accuracy Comparison
Model	Validation Accuracy
Baseline Neural Network	40.98%
Improved Neural Network	39.31%
The baseline model slightly outperformed the deeper architecture, showing that increasing complexity alone does not always improve performance.

Practical Applications
Potential real-world applications include:

Digital photo organization
Product image classification
Retail inventory management
Multimedia search systems
Automated content tagging
Challenges and Future Work
Future improvements could include:

Convolutional Neural Networks (CNNs)
Transfer Learning
Hyperparameter Optimization
Additional Data Augmentation
Early Stopping and Learning Rate Scheduling
These techniques are expected to significantly improve classification performance on image datasets.

Repository Structure
Assignment12/
│
├── Assignment12_NeuralNetwork.ipynb
├── Assignment12_Report.pdf
├── README.md

Author
Jean Marie Vianney Munyeshyaka