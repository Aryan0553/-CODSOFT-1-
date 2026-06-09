# 💳 Credit Card Fraud Detection using Machine Learning

## 📌 Project Overview

This project focuses on detecting fraudulent credit card transactions using Machine Learning algorithms. The dataset contains anonymized transaction features (V1–V28), transaction amount, and class labels indicating whether a transaction is fraudulent or genuine.

The goal is to build a classification model that can accurately identify fraudulent transactions and help reduce financial losses.

---

## 🎯 Objectives

- Analyze credit card transaction data.
- Perform data preprocessing and feature scaling.
- Handle class imbalance using class weighting.
- Train Machine Learning models.
- Evaluate model performance using classification metrics.
- Visualize important insights and results.

---

## 📂 Dataset Features

| Feature | Description |
|----------|-------------|
| Time | Time elapsed between transactions |
| V1 - V28 | PCA transformed features |
| Amount | Transaction amount |
| Class | Target variable (0 = Genuine, 1 = Fraud) |

---

## 🛠 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn

---

## 📊 Exploratory Data Analysis (EDA)

The following analyses were performed:

- Dataset Overview
- Missing Value Check
- Statistical Summary
- Fraud vs Genuine Transaction Analysis
- Transaction Amount Distribution
- Correlation Heatmap
- Feature Importance Analysis

---

## ⚙ Data Preprocessing

### 1. Missing Value Check

Checked the dataset for null values.

### 2. Feature Scaling

Standardized:

- Time
- Amount

using StandardScaler.

### 3. Feature Selection

Input Features:

```python
Time, V1-V28, Amount
```

Target Feature:

```python
Class
```

---

## 🤖 Machine Learning Models

### Logistic Regression

Used as a baseline classification model.

### Random Forest Classifier

Used for improved fraud detection and feature importance analysis.

Configuration:

```python
RandomForestClassifier(
    n_estimators=20,
    class_weight='balanced',
    random_state=42,
    n_jobs=-1
)
```

---

## 📈 Evaluation Metrics

The following metrics were used:

- Accuracy
- Precision
- Recall
- F1 Score
- Confusion Matrix

### Why Recall is Important?

In fraud detection, missing a fraudulent transaction can be costly. Therefore, Recall is one of the most important evaluation metrics.

---

## 📊 Visualizations

### Fraud vs Genuine Transactions

Count plot showing class distribution.

### Transaction Amount Distribution

Histogram showing transaction amount frequency.

### Correlation Heatmap

Shows relationships among features.

### Confusion Matrix

Visual representation of model predictions.

### Feature Importance

Displays the most important features influencing fraud detection.

---

## 🚀 Project Workflow

1. Import Libraries
2. Load Dataset
3. Data Understanding
4. Data Cleaning
5. Exploratory Data Analysis
6. Feature Scaling
7. Train-Test Split
8. Logistic Regression Model
9. Random Forest Model
10. Model Evaluation
11. Visualization
12. Conclusion

---

## 📋 Results

- Successfully classified fraudulent and genuine transactions.
- Random Forest achieved better performance than Logistic Regression.
- Class balancing improved fraud detection capability.
- Important transaction patterns were identified through feature importance analysis.

---

## 🔮 Future Improvements

- Apply SMOTE for advanced imbalance handling.
- Use XGBoost and LightGBM models.
- Deploy the model using Flask or Streamlit.
- Create a real-time fraud detection dashboard.

---

## 📚 Conclusion

This project demonstrates how Machine Learning can be used to detect fraudulent credit card transactions effectively. By applying data preprocessing, visualization, and classification algorithms, the model can identify suspicious transactions and assist financial institutions in reducing fraud-related losses.

---

## 👨‍💻 Author

Aryan Nigam

Machine Learning & Data Analytics Enthusiast


