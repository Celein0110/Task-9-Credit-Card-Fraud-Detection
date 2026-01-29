# Credit Card Fraud Detection using Random Forest

## 📌 Project Overview
This project focuses on detecting fraudulent credit card transactions using **Machine Learning**, specifically the **Random Forest** algorithm.  
Since fraud datasets are highly **imbalanced**, evaluation is done using **Precision, Recall, and F1-score** instead of accuracy.

This task is part of the **AI & ML Internship – Task 9**.

---

## 📂 Dataset
- **Name:** Credit Card Fraud Detection Dataset  
- **Source:** Kaggle (UCI ML Repository)
- **File:** `creditcard.csv`
- **Description:**
  - `Class = 0` → Legitimate transaction  
  - `Class = 1` → Fraudulent transaction  
  - Dataset is highly imbalanced

---

## 🛠 Tools & Libraries Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib

---

## 🔄 Workflow
1. Load and explore dataset
2. Analyze class imbalance
3. Split features and target variable
4. Train-test split using **stratified sampling**
5. Train **Logistic Regression** as baseline model
6. Train **Random Forest Classifier**
7. Evaluate models using Precision, Recall, F1-score
8. Plot **Confusion Matrix**
9. Plot **Feature Importances**
10. Save trained model as `.pkl`

---

## 📊 Evaluation Metrics
Due to class imbalance, the following metrics are used:
- Precision
- Recall
- F1-score

Accuracy is avoided as it can be misleading in fraud detection problems.

---

## 📈 Visualizations
- Confusion Matrix
- Feature Importance Plot (Top 10 Features)

---

## 💾 Model Saving
The trained Random Forest model is saved using `joblib`:

