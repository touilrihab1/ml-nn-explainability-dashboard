# ML Neural Network Explainability Dashboard

This repository demonstrates building deep neural networks (NNs) for supervised tasks and exploring model explainability.  
It includes both **regression** and **classification** tasks with public datasets, showcasing:

- Model performance evaluation
- Feature importance analysis
- Local and global explainability
- Interactive dashboards with Plotly & Dash

---

## Notebooks

### 1. Regression NN Notebook
- Dataset: Public regression dataset (e.g., Boston Housing, California Housing)
- Tasks:
  - Build fully connected deep neural networks using Keras
  - Experiment with:
    - Number of layers and neurons
    - Activation functions
    - Dropout layers
    - Training parameters
  - Evaluate performance (R², MSE, MAE) with 5-fold cross-validation
  - Compare results with classical ML models (Random Forest, XGBoost, CatBoost, LightGBM)
  - Feature importance:
    - Drop Column Importance
    - Permutation Importance
    - Comparison with linear regression and tree-based models
  - Local explanations using LIME for selected observations
  - Partial Dependence Plots (PDP) to study feature influence

### 2. Classification NN Notebook
- Dataset: Public classification dataset (e.g., Titanic, Iris)
- Tasks:
  - Build fully connected deep neural networks using Keras
  - Experiment with architecture and parameters as above
  - Evaluate performance (accuracy, confusion matrix) with 5-fold cross-validation
  - Compare results with classical ML models
  - Feature importance:
    - Drop Column Importance
    - Permutation Importance
    - Logistic regression coefficients
    - Tree-based models
  - Local explanations using LIME for selected instances
  - Partial Dependence Plots (PDP)

---

## Dashboard
Interactive dashboard built using **Dash + Plotly** to explore:
- Performance of top 3 NN models
- Feature importance (global & local)
- Predictions vs true values / confusion matrix
- Partial dependence plots for each feature
- Interactive controls:
  - Dropdowns/Radio buttons to select models
  - Multiple checkboxes to select metrics
  - Tabs for data overview, metrics, predictions, and feature analysis

---

## Libraries & Tools
- Python 3.x
- Keras / TensorFlow
- Scikit-learn
- XGBoost, CatBoost, LightGBM
- Pandas, NumPy
- Plotly, Dash
- LIME (`lime` package)
- Matplotlib, Seaborn

---

## How to Run
1. Open notebooks in Google Colab or Jupyter Notebook.
2. Install required libraries (if needed):
```bash
pip install numpy pandas scikit-learn matplotlib seaborn plotly dash xgboost catboost lightgbm lime tensorflow
