Loan Eligibility Prediction – README
📌 Project Overview

This project focuses on predicting loan eligibility using data science and machine learning techniques. The dataset contains information about applicants such as gender, marital status, income, loan amount, credit history, and loan status.

The workflow includes:

Data preprocessing
Exploratory Data Analysis (EDA)
Feature engineering
Model training & evaluation using multiple classification algorithms

📂 Dataset Description

Key columns in the dataset include:
Loan_ID – Unique identifier
Gender – Male/Female
Married – Applicant’s marital status
ApplicantIncome – Monthly income of applicant
LoanAmount – Loan amount requested
Credit_History – Credit record of applicant
Loan_Status – Target variable (Y = Yes, N = No)

🛠 Python Libraries Used
Data Handling & Preprocessing
pandas – For handling structured data (dataframes, CSV files, cleaning)
numpy – For numerical operations

Data Visualization

matplotlib – For creating basic plots (pie chart, bar chart, confusion matrix, etc.)
seaborn – For advanced visualizations (count plots, boxplots, heatmaps, etc.)
Machine Learning & Model Development

scikit-learn (sklearn)
train_test_split – For splitting dataset into training and testing sets
StandardScaler – For feature scaling (normalization)
SVC – Support Vector Classifier
KNeighborsClassifier – K-Nearest Neighbors
RandomForestClassifier – Random Forest
LogisticRegression – Logistic Regression
confusion_matrix, plot_confusion_matrix, accuracy_score, roc_auc_score – For evaluation

📊 Models Implemented

Logistic Regression
Support Vector Classifier (SVC)
K-Nearest Neighbors (KNN)
Random Forest Classifier

The performance of each model is evaluated using:

Accuracy Score
ROC AUC Score
Confusion Matrix

🚀 How to Run the Project

Install dependencies:

pip install pandas numpy matplotlib seaborn scikit-learn


Load the dataset (CSV format).
Run preprocessing and EDA steps.
Train models and compare accuracy results.

📈 Insights from the Analysis

Loan approval is strongly influenced by Credit History.
Married applicants generally request higher loan amounts than unmarried applicants.
Gender also plays a role: males tend to request higher loan amounts.
Imbalanced data handling is necessary for fair predictions.
