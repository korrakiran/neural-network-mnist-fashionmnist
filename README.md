

# MNIST & Fashion-MNIST Neural Network Projects (TensorFlow / Keras)

This repository contains two image classification projects built with **TensorFlow** and **Keras** using fully connected neural networks. The projects demonstrate a complete deep learning workflow — from data loading and preprocessing to model training, evaluation, and prediction.

The focus is on building clean, reproducible pipelines for grayscale image classification using dense neural network architectures.

---

# Project 1 — MNIST Digit Classifier

A neural network model that recognizes handwritten digits (0–9) from the MNIST dataset.

## Overview
- Dataset: MNIST handwritten digits
- Images: 28×28 grayscale
- Classes: 10 digits
- Task: Multi-class classification

## Pipeline
- Load dataset from Keras datasets API
- Visualize sample digit images
- Normalize pixel values to 0–1 range
- Flatten images into 784-length vectors
- One-hot encode labels
- Build fully connected neural network
- Train using SGD optimizer and categorical crossentropy loss
- Evaluate on test data
- Generate predictions for new samples

## Model
- Dense input layer (784 units)
- Hidden layers with ReLU activation
- Softmax output layer (10 classes)

---

# Project 2 — Fashion-MNIST Classifier (Fully Connected NN)

A fully connected neural network that classifies clothing items from the Fashion-MNIST dataset.

## Overview
- Dataset: Fashion-MNIST
- Images: 28×28 grayscale
- Classes: 10 apparel categories
- Task: Multi-class classification

## Pipeline
- Load Fashion-MNIST dataset
- Visualize sample images and class distribution
- Normalize pixel values
- Flatten images into feature vectors
- One-hot encode labels
- Build fully connected neural network
- Train with validation split
- Track training and validation metrics
- Plot accuracy and loss curves
- Evaluate on test data
- Run prediction on sample inputs

## Model
- Dense hidden layers with ReLU activation
- Softmax output layer
- Configured to balance model capacity and generalization

---

# Tech Stack

- Python
- TensorFlow
- Keras
- NumPy
- Matplotlib

---

# Installation

```bash
pip install tensorflow numpy matplotlib
