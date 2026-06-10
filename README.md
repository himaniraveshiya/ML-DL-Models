# Machine Learning and Deep Learning Classification Models

---

# Project Overview

This project implements and compares various Machine Learning and Deep Learning classification models on real-world datasets.

The objective is to evaluate model performance and understand how different algorithms behave on tabular data and image data.

---

# Datasets Used

## 1. Titanic Dataset

Purpose: Survival Prediction

Features:

* Passenger Class
* Age
* Gender
* Fare
* Family Information

Target:

* Survived / Not Survived

---

## 2. Fashion-MNIST Dataset

Purpose: Image Classification

Details:

* 70,000 grayscale images
* 28 × 28 pixels
* 10 fashion categories

Examples:

* T-Shirt
* Trouser
* Pullover
* Dress
* Sneaker
* Bag

---

## 3. Heart Disease Dataset

Purpose: Disease Prediction

Features:

* Age
* Blood Pressure
* Cholesterol
* Heart Rate
* Medical Test Results

Target:

* Presence or Absence of Heart Disease

---

# Machine Learning Models

| Model                        | Dataset |
| ---------------------------- | ------- |
| Logistic Regression          | Titanic |
| Decision Tree                | Titanic |
| Random Forest                | Titanic |
| K-Nearest Neighbors (KNN)    | Titanic |
| Support Vector Machine (SVM) | Titanic |

---

# Deep Learning Models

| Model                              | Dataset       |
| ---------------------------------- | ------------- |
| Artificial Neural Network (ANN)    | Fashion-MNIST |
| Convolutional Neural Network (CNN) | Fashion-MNIST |
| CNN + Dropout                      | Fashion-MNIST |
| Deep Neural Network (DNN)          | Heart Disease |
| DNN + Dropout                      | Heart Disease |

---

# Technologies Used

Python

Pandas

NumPy

Scikit-Learn

TensorFlow

Keras

Matplotlib

Kaggle Notebooks

GitHub

---

# Results

The models were evaluated using classification accuracy.

### Machine Learning

| Model               | Accuracy   |
| ------------------- | ---------- |
| Logistic Regression |   100%     |
| Decision Tree       |   100%     |
| Random Forest       |   100%     |
| KNN                 |   64.28%   |
| SVM                 |   60.71%   |

### Deep Learning

| Model         | Accuracy   |
| ------------- | ---------- |
| ANN           | 87.41%     |
| CNN           | 90.09%     |
| CNN + Dropout | 89.68%     |
| DNN           | 88.29%     |
| DNN + Dropout | 82.92%     |

---

# Conclusion

This project successfully demonstrates the implementation of both Machine Learning and Deep Learning models on different datasets.

Machine Learning models were trained on the Titanic dataset, while Deep Learning models were applied to Fashion-MNIST and Heart Disease datasets.

The comparison highlights how model architecture and dataset type influence classification performance.
