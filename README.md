# 📊 Lending Club Credit Risk Prediction

An end-to-end **Credit Risk Prediction** project using the **Lending Club Loan Dataset** to identify whether a borrower is likely to fully repay a loan or default. This project demonstrates the complete machine learning lifecycle, from exploratory data analysis and feature engineering to model development and evaluation using **XGBoost**.

---

## 🎯 Business Objective

Financial institutions face significant losses due to loan defaults. The objective of this project is to build a machine learning model that predicts whether a borrower is likely to default before loan approval.

The insights from this model can help lenders:

- Reduce credit risk
- Improve loan approval decisions
- Minimize financial losses
- Enhance portfolio quality

---

## 🎯 Problem Statement

Given historical loan application and borrower information, build a binary classification model that predicts the probability of loan default.

### Target Variable

| Value | Meaning |
|------:|---------|
| 0 | Fully Paid |
| 1 | Charged Off / Default |

---

# 📂 Project Workflow

This project covers the complete data science pipeline:

### ✔ Data Preparation

- Data Loading
- Target Variable Creation
- Stratified Sampling
- Unique Identifier Generation
- Chronological Sorting

---

### ✔ Exploratory Data Analysis (EDA)

- Dataset Overview
- Missing Value Analysis
- Numerical Variable Analysis
- Categorical Variable Analysis
- Date Variable Analysis
- Target Distribution Analysis

---

### ✔ Feature Engineering & Variable Reduction

- Identifier Removal
- Date Variable Removal
- High Missing Value Removal
- Low Variance Filtering
- High Cardinality Analysis
- Information Value (IV) Analysis
- Correlation Analysis
- Variance Inflation Factor (VIF)
- XGBoost Feature Importance
- Feature Selection

---

### ✔ Data Preprocessing

- Missing Value Treatment
- Outlier Treatment
- Feature Selection
- Development Dataset Creation
- Out-of-Time (OOT) Dataset Creation

---

### ✔ Model Development

- Train-Test Split
- XGBoost Classifier
- Hyperparameter Tuning
- Multiple Model Experiments
- Final Model Selection

---

### ✔ Model Evaluation

- Accuracy
- ROC-AUC Score
- Confusion Matrix
- Classification Report
- Out-of-Time Validation

---

# 🛠 Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- Matplotlib
- Seaborn
- Statsmodels
- Jupyter Notebook

---

# 📈 Model Performance

| Dataset | ROC-AUC | Accuracy |
|---------|--------:|---------:|
| Training | **0.8141** | **0.8254** |
| Validation | **0.7565** | **0.8101** |
| Out-of-Time | **0.7208** | **0.7758** |

The decrease in performance on the Out-of-Time dataset highlights the importance of evaluating credit risk models on future data to assess their robustness and generalization capability.

---

# 📁 Repository Structure

```text
Lendingclubdata-credit-risk-prediction/
│
├── LendingClub_Credit_Risk_Complete.ipynb
├── README.md
├── requirements.txt
├── .gitignore
├── data/
└── images/
```

---

# 📊 Dataset

This project uses the **Lending Club Loan Dataset** from Kaggle.

The raw dataset is **not included** in this repository due to its large size.

To run this notebook locally, place the dataset in:

```text
data/loan.csv
```

---

# 💡 Key Learnings

Through this project, I gained practical experience in:

- End-to-end Machine Learning workflow
- Exploratory Data Analysis (EDA)
- Credit Risk Modelling
- Feature Engineering
- Variable Reduction Techniques
- Information Value (IV)
- Correlation Analysis
- Multicollinearity Detection using VIF
- Feature Importance Analysis
- Outlier Detection & Treatment
- Binary Classification using XGBoost
- Model Evaluation
- Out-of-Time (OOT) Validation
- Hyperparameter Tuning

---

# 🚀 Future Improvements

Potential enhancements include:

- Compare XGBoost with Logistic Regression, Random Forest and LightGBM
- Perform Threshold Optimization
- Handle Class Imbalance using SMOTE or Class Weights
- Probability Calibration
- SHAP-based Model Explainability
- Deploy the model using Streamlit or Flask
- Build an automated ML pipeline

---

# 📝 Note

This notebook preserves the complete analytical workflow, including exploratory analysis, feature engineering, variable reduction, hyperparameter tuning, and alternative modelling experiments to demonstrate the reasoning behind the final model development.

The dataset has intentionally not been uploaded due to its size.
data/loan.csv
