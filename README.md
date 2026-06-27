# Heart Disease Prediction Using Supervised Machine Learning

Minor Project 1 — AI Club, KIET Group of Institutions

---

## 📌 Problem Statement

Predict whether a patient has heart disease based on 13 clinical and demographic features such as age, cholesterol, blood pressure, chest pain type, and other medical attributes using supervised machine learning algorithms.

---

## 📊 Dataset

| Attribute | Detail |
|----------|--------|
| Name | Heart Disease Dataset (Kaggle) |
| Source | https://www.kaggle.com/datasets/johnsmith88/heart-disease-dataset |
| Samples | 1025 (before preprocessing) |
| Features | 13 input features + 1 target |
| Target | 0 = No Heart Disease, 1 = Heart Disease |

---

## 📁 Repository Structure

MinorProject1_AIClub_KIET/

├── data/ # Dataset (heart.csv)
├── model/ # Trained models (.pkl files)
├── notebook/ # Jupyter Notebook (.ipynb)
├── results/ # EDA plots & evaluation graphs
└── README.md


---

## ⚙️ Methodology

### 🔹 Preprocessing
- Checked missing values (none found)
- Removed duplicate records (723 duplicates removed)
- Applied StandardScaler (fit on training data only)

### 🔹 Exploratory Data Analysis (EDA)
- Target class distribution analysis
- Correlation heatmap
- Age distribution analysis
- Cholesterol distribution analysis
- Box plots for feature relationships

### 🔹 Models Used
- Logistic Regression  
- Decision Tree Classifier  
- Random Forest Classifier  

### 🔹 Train-Test Split
- 80% Training
- 20% Testing
- Stratified split for balanced classes

### 🔹 Evaluation Metrics
- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- Cross-validation (5-fold)

---

## 📈 Results

| Model | Accuracy | Precision | Recall | F1-Score |
|------|----------|-----------|--------|----------|
| Logistic Regression | 77.05% | 70.27% | 89.66% | 78.79% |
| Decision Tree | 73.77% | 74.07% | 68.97% | 71.43% |
| Random Forest | **83.61%** | **78.79%** | **89.66%** | **83.87%** |

---

## 🏆 Best Model

**Random Forest Classifier**

- Accuracy: **83.61%**
- Cross Validation Score: **82.78%**
- Best balance of precision and recall

---

## 📊 Key Observations

- Maximum Heart Rate (`thalach`) is the most important feature
- Chest pain type (`cp`) strongly influences prediction
- Random Forest provides the most stable performance across metrics
- Logistic Regression also performs competitively

---

## 📌 Conclusion

The project demonstrates the successful application of supervised machine learning techniques for predicting heart disease. Among the evaluated models, Random Forest achieved the best performance with 83.61% accuracy, making it the most suitable model for this dataset.

The system can assist in early detection of heart disease and support medical decision-making.

---

## 🛠 Tech Stack

Python · Pandas · NumPy · Scikit-learn · Matplotlib · Seaborn · Google Colab

---

## 👩‍💻 Author

Tanya Bhadana

---

## 📚 References

- Kaggle Dataset: https://www.kaggle.com/datasets/johnsmith88/heart-disease-dataset
