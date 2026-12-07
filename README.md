# Student Depression Prediction ML Project

This repository contains an end-to-end Machine Learning pipeline to predict student depression based on demographic, academic, and personal features using the **Student Depression Dataset**.

## 📊 Dataset Specifications
* **Total Samples:** 4,464
* **Features (12):** Gender, Age, Family background, Relationship status, Marital status, Living style, Current semester, CGPA, Friend circle, Health condition, Cost without study, Home division.
* **Target Column:** `Depression` (Yes / No)

## 🛠️ Data Preprocessing & Pipeline
1. **Handling Categorical Variables:** Label Encoding was applied to all object/categorical columns to convert them to numeric format compatible with machine learning algorithms.
2. **Train-Test Split:** The dataset was split into **80% training** and **20% testing** sets with stratification to ensure balanced target class distribution.

## 📈 Machine Learning Models Comparison
Multiple Classification Models were trained and evaluated on the test set. Here are the performance results:

| Model | Accuracy (%) |
| :--- | :---: |
| 🏆 **Decision Tree** | **99.33%** |
| 🥈 **Gradient Boosting** | **99.10%** |
| 🥉 **Random Forest** | **98.88%** |
| ⚙️ **Logistic Regression** | **85.44%** |
| 🔍 **K-Nearest Neighbors (KNN)** | **71.56%** |

## 🔑 Key Insights
* **Decision Tree Classifier** achieved the highest accuracy of **99.33%**.
* Feature Importance analysis revealed that **Health_condition**, **Relationship_status**, and **CGPA** are the top three most influential factors in predicting depression among students.
