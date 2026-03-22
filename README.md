# 🚗 Car Price Prediction (Machine Learning Project)

## 📌 Problem Statement
A Chinese automobile company aims to enter the US market and wants to understand the factors affecting car prices. The goal is to build a machine learning model that can predict car prices based on various features.

---

## 🎯 Business Objective
- Identify key variables affecting car prices  
- Build predictive models to estimate prices  
- Help management design better pricing strategies  

---

## 📂 Dataset
- Source: Market survey data (provided dataset)
- Contains features like:
  - Engine size
  - Horsepower
  - Fuel type
  - Car dimensions
  - Price (target variable)

---

## ⚙️ Project Workflow

### 1. Data Preprocessing
- Removed irrelevant columns
- Handled categorical variables using one-hot encoding
- Checked missing values
- Feature scaling for SVR

### 2. Models Implemented
- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor
- Gradient Boosting Regressor
- Support Vector Regressor (SVR)

### 3. Model Evaluation
Metrics used:
- R² Score
- Mean Squared Error (MSE)
- Mean Absolute Error (MAE)

---

## 📊 Results Summary

| Model              | Performance |
|------------------|------------|
| Linear Regression | Baseline   |
| Decision Tree     | Moderate   |
| Random Forest     | Best       |
| Gradient Boosting | High       |
| SVR               | Moderate   |

---

## 🏆 Best Model
**Random Forest Regressor / Gradient Boosting Regressor**

### ✅ Why?
- Captures complex relationships
- Handles non-linearity
- Provides better accuracy compared to linear models

---

## 🔍 Feature Importance
Top factors influencing price:
- Engine Size  
- Horsepower  
- Curb Weight  

---

## 🔧 Hyperparameter Tuning
- Used GridSearchCV
- Improved model performance after tuning

---

## 📈 Business Insights
- Cars with higher engine power and weight cost more
- Fuel type and brand also influence pricing
- Helps in designing budget vs premium cars

---

## 🛠️ Technologies Used
- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn

---

## 👩‍💻 Author
**Jane J Reji**

---

## ⭐ If you like this project
Give it a star ⭐ on GitHub!