# 💼 Salary Prediction Using Linear Regression

This project aims to predict the annual salary of individuals based on their age, gender, education level, job title, and years of experience using Linear Regression.

---

## 📊 Overview

The goal is to understand how different factors affect salaries and to build a regression model that can predict salary based on available employee attributes.

---

## 📂 Dataset

The dataset is collected from kaggle and contains the following columns:

- `Age`: Age of the employee
- `Gender`: Male / Female
- `Education Level`: Bachelor's / Master's / PhD
- `Job Title`: Employee's job role
- `Years of Experience`: Total work experience
- `Salary`: Annual salary in USD

📌 **Total Records:** 375  
📌 **Source:** Kaggle(Salary Prediction dataset)

---

## 📈 EDA & Visualization

Performed exploratory data analysis using box plots and correlation map to identify trends and outliers:
- Salary distribution by Gender
- Salary by Education Level
- Top 5 Job Titles vs Salary
- Correlation between Years of experience, Age and Salary
  
---

## 🤖 Modeling

Used **Linear Regression** from `scikit-learn` to train the model:
- Features: Age, Gender, Education Level, Years of Experience
- Target: Salary
- Used `train_test_split` with `random_state=42` for reproducibility

---

## ✅ Results

- **R² Score** on Test Set: *[92.05]*  
- Visualized actual vs predicted salary using scatter plot  
- Model performs well on general trends but may miss some nuances for rare job roles

---

## 🛠 Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Seaborn
- Matplotlib
- Jupyter Notebook


If you have any questions or suggestions, feel free to contact me!

