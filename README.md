# 🏠 House Price Prediction using Machine Learning

An end-to-end Machine Learning project that predicts house prices using **Linear Regression, Ridge Regression, and Random Forest Regression**.

## 📌 Project Overview

This project focuses on predicting house prices based on various property features using supervised machine learning techniques.

It covers the complete machine learning workflow, from data exploration and preprocessing to model training, evaluation, and comparison.

## 🎯 Objectives

- Explore and understand the house price dataset.
- Perform Exploratory Data Analysis (EDA).
- Handle numerical and categorical features.
- Build regression models to predict house prices.
- Evaluate model performance using standard metrics.
- Compare multiple regression algorithms.

## 📂 Dataset Description

The dataset contains **2,000 records and 10 columns**.

| Feature | Description |
|---|---|
| Id | Unique property identifier |
| Area | Property area |
| Bedrooms | Number of bedrooms |
| Bathrooms | Number of bathrooms |
| Floors | Number of floors |
| YearBuilt | Year of construction |
| Location | Property location |
| Condition | Property condition |
| Garage | Garage availability |
| Price | Target variable (house price) |

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## ⚙️ Machine Learning Workflow

1. Problem Definition
2. Data Collection and Understanding
3. Exploratory Data Analysis
4. Data Preprocessing
5. Feature Selection
6. Train-Test Split
7. Model Training
8. Prediction
9. Model Evaluation
10. Model Comparison and Improvement

## 🤖 Models Implemented

- Linear Regression
- Ridge Regression
- Random Forest Regression

## 📊 Model Evaluation

The models are evaluated using:

- **MAE:** Mean Absolute Error
- **RMSE:** Root Mean Squared Error
- **R² Score:** Coefficient of Determination

### Model Comparison

| Model | MAE | RMSE | R² Score |
|---|---:|---:|---:|
| Linear Regression | 243241.978 | 279859.726 | -0.007 |
| Ridge Regression | 243243.244 | 279859.104 | -0.007 |
| Random Forest | 251753.981 | 291402.529 | -0.091 |

**Observation:** Linear Regression achieved the lowest MAE among the three models. However, none of the models outperformed the baseline. The negative R² scores indicate that the models have poor predictive performance on the test dataset.

## 📈 Key Learnings

- Understanding the end-to-end machine learning lifecycle.
- Performing data preprocessing using Scikit-learn pipelines.
- Encoding categorical variables.
- Evaluating regression models.
- Interpreting model coefficients.
- Performing error analysis and model comparison.

## 🚀 Future Improvements

- Perform deeper feature engineering.
- Investigate outliers and unusual price distributions.
- Explore advanced ensemble regression algorithms.
- Apply hyperparameter tuning.
- Collect additional relevant property features.
- Improve model generalization and prediction accuracy.

## 👨‍💻 Author

**Yashwanth Raaj**

B.E. Computer Science and Engineering (Artificial Intelligence and Machine Learning)

Sri Sairam Engineering College

- GitHub: [yashwanthraaj1207-ops](https://github.com/yashwanthraaj1207-ops)
- LinkedIn: [Yashwanth Raaj](https://www.linkedin.com/in/yashwanthraaj1207/)

---

⭐ If you find this project useful, consider giving the repository a star!

*This project was developed for educational and machine learning practice purposes.*
