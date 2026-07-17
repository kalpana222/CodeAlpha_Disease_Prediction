# CodeAlpha_Disease_Prediction
Disease Prediction using Machine Learning |  CodeAlpha Machine learning  Internship

# ❤️ Disease Prediction from Medical Data

## 📌 Project Overview

This project focuses on predicting the likelihood of **Heart Disease** using Machine Learning techniques. The objective is to build and compare multiple classification models that can assist in identifying patients at risk based on their medical information.

The project follows a complete machine learning workflow, including data understanding, exploratory data analysis (EDA), feature engineering, data preprocessing, model building, model evaluation, and disease prediction.

---

## 📂 Dataset

- **Dataset:** Heart Disease Dataset
- **Records:** 920 Patients
- **Features:** 14 Medical Features (after data cleaning)
- **Target Variable:**
  - **0** → No Heart Disease
  - **1** → Heart Disease

---

## 🛠 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

## 📊 Exploratory Data Analysis (EDA)

The following visualizations were created to understand the dataset:

- Heart Disease Distribution
- Age Distribution
- Chest Pain Type Distribution
- Cholesterol Distribution
- Correlation Heatmap
- Age vs Heart Disease
- Cholesterol vs Heart Disease
- Max Heart Rate vs Heart Disease

---

## ⚙️ Data Preprocessing

The dataset was prepared using the following steps:

- Renamed feature columns
- Data cleaning
- Missing value handling
- Feature engineering
- Feature selection
- Train-Test Split
- Feature Scaling
- One-Hot Encoding for categorical variables

---

## 🤖 Machine Learning Models

The following classification algorithms were implemented:

- Logistic Regression
- Support Vector Machine (SVM)
- Random Forest Classifier

---

## 📈 Model Evaluation

The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC
- Confusion Matrix
- Classification Report

---

## 🏆 Best Performing Model

After comparing all models, the **Support Vector Machine (SVM)** achieved the best overall performance.

| Model | Accuracy |
|--------|---------:|
| Logistic Regression | 83.70% |
| ⭐ Support Vector Machine | **85.33%** |
| Random Forest | 84.24% |

---

## 🔮 Disease Prediction

The trained Support Vector Machine (SVM) model was used to predict whether a patient is likely to have heart disease based on their medical information. Prediction examples demonstrate both correct and incorrect classifications, highlighting that machine learning models provide probabilistic predictions and are not perfectly accurate.

---

## 🚀 Future Improvements

- Hyperparameter tuning
- Cross-validation
- Feature importance analysis
- Deployment using Flask or Streamlit
- Real-time heart disease prediction web application

---

## 🎓 Internship

This project was completed as part of the **CodeAlpha Machine Learning Internship**.

---

## 👩‍💻 Author

**Kalpana**

MCA Student | Aspiring Data Scientist & Machine Learning Enthusiast

---

## ⭐ Acknowledgement

Special thanks to **CodeAlpha** for providing this project as part of the Machine Learning Internship, helping me gain practical experience in applying machine learning techniques to healthcare data.
