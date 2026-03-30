# ML Neural Network Explainability Dashboard

This repository explores deep learning models for educational outcomes, focusing on predicting graduate admission probabilities and student academic success. It emphasizes model interpretability using Explainable AI (XAI) techniques like LIME.

## Projects Overview

### 1. Graduate Admission Probability Prediction
A regression project aimed at estimating the "Chance of Admit" for graduate school applicants.
- **Dataset:** `9_Graduate_Admission.xlsx`
- **Key Features:** GRE Score, TOEFL Score, University Rating, SOP, LOR, CGPA, and Research.
- **Model:** Deep Neural Network (Keras/TensorFlow) using 5 distinct architectures (ReLU, Tanh, and ELU activations).
- **Explainability:** Implements **LIME** (Local Interpretable Model-agnostic Explanations) and **Permutation Importance** to identify which academic factors most influence the prediction.

### 2. Student Success Classification
A binary classification project to predict whether a student will pass or fail based on demographic and academic data.
- **Dataset:** `10_Student_Performance.xlsx`
- **Target:** `pass_fail` (defined as G3 grade >= 10).
- **Model:** Multi-layer Perceptron testing 5 configurations (Leaky ReLU, Wide models, and High Regularization).
- **Performance:** The "Wide Mirror" architecture (Arch_5_Wide) achieved the highest average validation accuracy of **92.29%**.

## Tech Stack
- **Deep Learning:** TensorFlow, Keras
- **Explainability:** LIME (Local Interpretable Model-agnostic Explanations)
- **Analysis:** Scikit-Learn, Pandas, NumPy
- **Visualization:** Matplotlib, Seaborn

