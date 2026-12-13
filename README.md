# TNBOCW-PROJECT

# 🏥 Medical Insurance Cost Prediction

## 📌 Project Overview

Medical Insurance Cost Prediction is a Machine Learning Regression project that predicts individual medical insurance charges based on customer information such as age, gender, BMI, number of children, smoking habits, and residential region.

The main objective of this project is to build a Machine Learning model that estimates medical insurance costs using historical insurance data.

## 🎯 Problem Statement

Medical insurance charges vary depending on several factors, including age, BMI, smoking habits, and family size.

Predicting insurance costs manually can be difficult. This project uses Machine Learning algorithms to analyze customer information and predict their estimated medical insurance charges.

## 📂 Dataset Information

The dataset contains the following features:

| Feature | Description |
|---|---|
| age | Age of the customer |
| sex | Gender of the customer |
| bmi | Body Mass Index |
| children | Number of children |
| smoker | Smoking status |
| region | Residential region |
| charges | Medical insurance charges (Target Variable) |

- Total Records: 1,435
- Total Features: 7
- Target Variable: charges
- Problem Type: Regression

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## 🔍 Project Workflow

### 1. Data Collection
Collected the medical insurance dataset for analysis and model development.

### 2. Data Preprocessing
- Checked missing values.
- Checked duplicate records.
- Identified numerical and categorical features.
- Prepared the dataset for Machine Learning.

### 3. Exploratory Data Analysis (EDA)
- Analyzed age distribution.
- Visualized BMI distribution.
- Studied insurance charges based on smoking status.
- Analyzed the relationship between BMI and insurance charges.
- Used different visualizations to understand data patterns.

### 4. Data Encoding
- Applied Label Encoding to categorical binary features such as sex and smoker.
- Applied One-Hot Encoding to the region feature.

### 5. Feature Scaling
Applied StandardScaler to numerical input features to standardize their values before model training.

### 6. Train-Test Split
Split the dataset into:
- 80% Training Data
- 20% Testing Data

### 7. Model Training
Trained a Machine Learning Regression model using the prepared dataset to predict medical insurance charges.

### 8. Model Evaluation
Evaluated the model using the following metrics:

| Evaluation Metric | Result |
|---|---:|
| MAE | 4,177.05 |
| MSE | 35,478,020.68 |
| R² Score | 0.8069 (80.69%) |

**MAE (Mean Absolute Error):** Measures the average absolute difference between actual and predicted insurance charges.

**MSE (Mean Squared Error):** Measures the average squared difference between actual and predicted insurance charges.

**R² Score:** Indicates how much variation in insurance charges is explained by the model.

## 📊 Results

The model achieved an R² Score of 80.69%, indicating that it explains approximately 80.69% of the variation in medical insurance charges.

The model obtained an average absolute prediction error of approximately 4,177.05 charge units.

## 💡 Key Learnings

- Data preprocessing and cleaning.
- Exploratory Data Analysis.
- Label Encoding and One-Hot Encoding.
- Feature Scaling using StandardScaler.
- Regression model development.
- Model evaluation using MAE, MSE, and R² Score.

## 🚀 Future Improvements

- Experiment with advanced regression algorithms.
- Perform hyperparameter tuning.
- Improve prediction performance.
- Build an interactive web application for insurance cost prediction.

## 👨‍💻 Author

**Arun Kumar T**

B.Tech – Artificial Intelligence and Data Science


