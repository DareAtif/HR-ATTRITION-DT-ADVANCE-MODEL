# HR Employee Attrition Prediction using Decision Tree

## 📌 Project Overview

Employee attrition is a major challenge for organizations.
This project uses a **Machine Learning Decision Tree model** to predict whether an employee is likely to leave the company.

The goal is to help HR departments identify high-risk employees and take proactive retention actions.

---

## 📊 Dataset

Dataset: **HR Employee Attrition Dataset**

Features include:

* Age
* MonthlyIncome
* JobRole
* OverTime
* DistanceFromHome
* TotalWorkingYears
* JobSatisfaction
* Attrition (Target Variable)

Target Variable:

```
Attrition
0 → Employee stays
1 → Employee leaves
```

---

## 🧠 Machine Learning Model

Algorithm used:

**Decision Tree Classifier**

Why Decision Tree?

* Easy to interpret
* Works well with classification problems
* Provides feature importance insights

---

## ⚙️ Project Pipeline

1. Data Loading
2. Data Cleaning
3. Feature Encoding
4. Train Test Split
5. Decision Tree Model Training
6. Model Evaluation
7. Feature Importance Analysis

---

## 📈 Model Evaluation

Metrics used:

* Accuracy Score
* Confusion Matrix
* Classification Report

Example Output:

```
Accuracy: 0.86
```

---

## 🔍 Feature Importance

Top features affecting employee attrition:

* OverTime
* MonthlyIncome
* Age
* DistanceFromHome
* JobLevel

These insights can help HR teams make data-driven decisions.

---

## 📂 Project Structure

```
HR-Attrition-DecisionTree-Project
│
├── data
│   └── HR-Employee-Attrition.csv
│
├── notebooks
│   └── hr-attrition-EDA.ipynb
│
├── requirements.txt
├── README.md
```

---

## 🚀 How to Run the Project

### 1️⃣ Clone the Repository

```
git clone https://github.com/yourusername/hr-attrition-decision-tree.git
```

### 2️⃣ Install Dependencies

```
pip install -r requirements.txt
```

### 3️⃣ Run Jupyter Notebook

```
jupyter notebook
```

---

## 💡 Business Insights

* Employees working overtime are more likely to leave.
* Lower income employees show higher attrition risk.
* Younger employees change jobs more frequently.
* Long distance from home increases attrition probability.

---

## 📌 Future Improvements

* Random Forest Model
* XGBoost Model
* Hyperparameter Tuning
* SHAP Explainable AI
* Interactive Dashboard

---

## 👨‍💻 Author

**Sayed Atif Hosen**

LinkedIn
https://www.linkedin.com/in/sayedatifhosen/

GitHub
https://github.com/DareAtif

---

⭐ If you like this project, please give it a star!
