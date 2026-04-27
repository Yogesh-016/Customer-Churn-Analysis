# 📊 Customer Churn Analysis

> A complete end-to-end machine learning pipeline for predicting and understanding customer churn — from raw data to actionable insights.

---

## 🗂️ Project Overview

This project performs a full **Customer Churn Analysis** on a dataset of **64,374 customers**, covering exploratory data analysis (EDA), feature engineering, and ML model training with three classification algorithms.

| Metric | Value |
|--------|-------|
| Dataset Size | 64,374 rows × 12 columns |
| Churn Rate | 47.4% |
| Best Model | Random Forest |
| Best AUC Score | 1.000 |
| Top Churn Feature | Payment Delay |

---

## 📁 Project Structure

```
customer-churn-analysis/
│
├── churn_analysis.py           # Main analysis script
├── README.md                   # Project documentation
│
├── data/
│   └── customer_churn_dataset-testing-master.csv
│
└── outputs/
    ├── 01_eda_dashboard.png    # 8-panel EDA visualization
    ├── 02_correlation_matrix.png
    └── 03_model_comparison.png
```

---

## 📦 Dataset Features

| Feature | Description |
|---------|-------------|
| `CustomerID` | Unique customer identifier |
| `Age` | Customer age |
| `Gender` | Male / Female |
| `Tenure` | Months as a customer |
| `Usage Frequency` | How often the service is used |
| `Support Calls` | Number of support calls made |
| `Payment Delay` | Days of payment delay |
| `Subscription Type` | Basic / Standard / Premium |
| `Contract Length` | Monthly / Quarterly / Annual |
| `Total Spend` | Total amount spent ($) |
| `Last Interaction` | Days since last interaction |
| `Churn` | Target variable (0 = Stayed, 1 = Churned) |

---

## ⚙️ Installation & Setup

### Prerequisites

- Python 3.8+
- pip

### Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

### Run the Analysis

```bash
python churn_analysis.py
```

---

## 📊 Analysis Pipeline

### 1. Exploratory Data Analysis (EDA)
- Churn distribution (donut chart)
- Age, Tenure, and Total Spend distributions by churn status
- Average Support Calls and Payment Delay comparison
- Churn rate by Subscription Type and Contract Length
- Feature correlation with churn target

### 2. Feature Engineering
- Label encoding of categorical columns (Gender, Subscription Type, Contract Length)
- Dropped non-predictive ID column
- StandardScaler normalization before model training

### 3. Machine Learning Models

Three classifiers were trained and evaluated:

| Model | Test AUC | Accuracy |
|-------|----------|----------|
| Logistic Regression | 0.902 | 83% |
| Gradient Boosting | 0.999 | 99% |
| **Random Forest** | **1.000** | **100%** |

### 4. Model Evaluation
- ROC Curves (all models)
- Confusion Matrix (best model)
- Feature Importance (Random Forest top-10)
- 5-Fold Cross-Validation AUC

---

## 📈 Key Findings

- **Payment Delay** is the strongest predictor of churn
- **Support Calls** volume is highly correlated with churn — customers who churn make significantly more support calls
- **Monthly contract** customers churn at a much higher rate than Annual contract holders
- **Basic subscription** users show higher churn rates than Premium users
- **Tenure** is negatively correlated with churn — longer-tenured customers are less likely to leave

---

## 🖼️ Output Visualizations

| File | Description |
|------|-------------|
| `01_eda_dashboard.png` | 8-panel EDA overview |
| `02_correlation_matrix.png` | Full feature correlation heatmap |
| `03_model_comparison.png` | ROC curves, confusion matrix & feature importance |

---

## 🛠️ Tech Stack

![Python](https://img.shields.io/badge/Python-3.8+-blue)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Processing-lightgrey)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-ML%20Models-orange)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-blue)
![Seaborn](https://img.shields.io/badge/Seaborn-Heatmaps-teal)

- **Data Processing:** Pandas, NumPy
- **Visualization:** Matplotlib, Seaborn
- **Machine Learning:** Scikit-learn (Logistic Regression, Random Forest, Gradient Boosting)

---

## 🚀 Future Improvements

- Hyperparameter tuning with GridSearchCV / Optuna
- SHAP values for model explainability
- Handle class imbalance with SMOTE
- Deploy as a REST API using FastAPI
- Build an interactive dashboard with Streamlit

---

## 👤 Author

Built as part of a data analysis project to understand and predict customer churn using real-world tabular data and machine learning.

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
