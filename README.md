# Perceptron Trick

## 📌 Project Overview

This project demonstrates the **Perceptron Trick**, one of the fundamental concepts behind the Perceptron Learning Algorithm. It explains how the model updates its weights whenever it misclassifies a data point, gradually shifting the decision boundary until the classes are correctly separated.

Using a synthetic dataset generated with Scikit-Learn, the notebook provides a visual and intuitive understanding of how perceptrons learn through iterative weight updates.

---

## 🎯 Objectives

* Understand the Perceptron Trick
* Learn how perceptrons update weights
* Visualize the movement of the decision boundary
* Understand linear separability
* Build intuition behind the Perceptron Learning Algorithm

---

## 📂 Dataset

**Dataset Used:** `make_classification`

A synthetic binary classification dataset generated using Scikit-Learn to demonstrate the Perceptron Learning Algorithm and decision boundaries.

---

## 📖 Concepts Covered

* Perceptron
* Perceptron Trick
* Linear Classification
* Decision Boundary
* Weight Updates
* Bias Updates
* Learning Rate
* Linear Separability
* Binary Classification

---

## 🛠️ Libraries Used

* Python
* NumPy
* Matplotlib
* Scikit-Learn

---

## ⚙️ Implementation Steps

### Data Preparation

* Generate a binary classification dataset
* Visualize the data points

### Model Initialization

* Initialize weights and bias
* Set the learning rate

### Perceptron Updates

* Predict class labels
* Identify misclassified points
* Update weights and bias using the Perceptron Trick

### Decision Boundary

* Visualize the decision boundary
* Observe how it changes after each update

### Analysis

* Study convergence behavior
* Understand how misclassified points influence learning

---

## 🔍 Key Observations

* Only misclassified samples trigger weight updates.
* The decision boundary gradually moves toward the correct position.
* The learning rate controls the size of each update.
* The algorithm converges when the data is linearly separable.

---

## ✅ Advantages

* Easy to understand and implement
* Builds intuition for neural networks
* Demonstrates iterative learning
* Forms the foundation of modern deep learning algorithms
* Helps visualize how classification models learn

---

## 💻 Technologies Used

* Python
* NumPy
* Matplotlib
* Scikit-Learn

---

## 🏁 Conclusion

The Perceptron Trick is the core learning mechanism of the Perceptron algorithm. By implementing and visualizing it step by step, this project provides a clear understanding of how simple neural network models adjust their parameters to correctly classify data and learn linear decision boundaries.


