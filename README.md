# ❤️ Heart Disease Prediction using Machine Learning

## 📌 Problem Statement
Heart disease is one of the leading causes of death worldwide. This project aims to predict whether a patient has heart disease using machine learning techniques based on medical attributes.

---

## 📊 Dataset
- Source: Kaggle Heart Disease Dataset  
- Link: https://www.kaggle.com/datasets/johnsmith88/heart-disease-dataset  
- Records: 1025  
- Features: 14  

---

## ⚙️ Methodology

1. Data Preprocessing
   - Missing value check (none found)
   - Removed 723 duplicate records
   - Feature scaling using StandardScaler

2. Exploratory Data Analysis
   - Correlation heatmap
   - Age distribution
   - Cholesterol distribution
   - Target class distribution

3. Machine Learning Models Used
   - Logistic Regression
   - Decision Tree
   - Random Forest

---

## 📈 Model Performance

| Model | Accuracy |
|------|----------|
| Logistic Regression | 77.05% |
| Decision Tree | 73.77% |
| Random Forest | 83.61% |

---

## 🏆 Best Model
Random Forest Classifier

- Accuracy: 83.61%
- Cross Validation Score: 82.78%

---

## 📊 Evaluation Metrics
- Accuracy
- Precision
- Recall
- F1 Score
- Confusion Matrix

---

## 📌 Results

- Random Forest performed best among all models
- Important features:
  - thalach
  - cp
  - oldpeak
  - thal
  - ca

---

## 🚀 Conclusion
This project demonstrates how machine learning can be used to predict heart disease effectively using patient medical data. Random Forest gave the best performance and is selected as the final model.

---

## 👩‍💻 Author
Tanya Bhadana