# 🫀 Heart Disease Prediction

## 📌 Overview
This repository contains a machine learning data science project aimed at predicting the likelihood of heart disease in patients based on various clinical parameters. By leveraging patient data such as age, blood pressure, cholesterol levels, and ECG results, this project builds predictive models to assist in early detection and diagnosis.

## 📂 Repository Structure
* `heart.csv`: The dataset containing 918 patient records and 11 clinical features.
* `heart.ipynb`: The main Jupyter Notebook containing the end-to-end machine learning pipeline, including Data Cleaning, Exploratory Data Analysis (EDA), Feature Engineering, and Model Training.
* `README.md`: Project documentation.

## 📊 Dataset Description
The dataset consists of 918 observations with the following key attributes:
* **Numerical Features**: `Age`, `RestingBP` (Blood Pressure), `Cholesterol`, `FastingBS` (Fasting Blood Sugar), `MaxHR` (Maximum Heart Rate), `Oldpeak`.
* **Categorical Features**: `Sex`, `ChestPainType`, `RestingECG`, `ExerciseAngina`, `ST_Slope`.
* **Target Variable**: `HeartDisease` (1 = Heart Disease, 0 = Normal).

*Note: In the notebook, categorical variables have been successfully preprocessed using One-Hot Encoding.*

## 🛠️ Project Workflow

### 1. Data Cleaning & Preprocessing
* Handled missing or zero-values in critical columns (e.g., Cholesterol).
* Converted categorical variables into one-hot encoded formats (`Sex_M`, `ChestPainType_ATA`, etc.) for machine learning compatibility.

### 2. Feature Engineering & Extraction
To improve model performance, domain-specific features were engineered:
* **Heart Rate Deficit**: Calculated the difference between theoretical maximum heart rate (220 - Age) and actual `MaxHR`.
* **Clinical Binning**: Flagged critical medical thresholds (e.g., High Blood Pressure >= 130).
* **Interaction Terms**: Captured the compounded risk of specific features (e.g., Age interacted with Oldpeak).
* **PCA (Principal Component Analysis)**: Explored dimensionality reduction for continuous variables to isolate the most significant variance components.

### 3. Model Training & Evaluation
*(Add your specific models here, e.g., Logistic Regression, Random Forest, XGBoost)*
* Models were trained to classify the presence or absence of heart disease.
* Performance was evaluated using standard classification metrics (Accuracy, Precision, Recall, F1-Score).

## 🚀 How to Run the Project

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/shaheer-developer/heart-disease-prediction.git](https://github.com/shaheer-developer/heart-disease-prediction.git)
   cd heart-disease-prediction
