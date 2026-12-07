Loan Eligibility and Credit Risk Prediction System

Project Overview

The Loan Eligibility and Credit Risk Prediction System is a machine learning application developed to predict loan approval outcomes based on applicant information.

The project explores how machine learning algorithms can analyse historical loan application data, identify patterns and support loan eligibility assessment.

The system provides an interactive interface where users can enter applicant information and receive a prediction of whether an application is likely to be approved or rejected.

Problem Statement

Loan application assessment involves analysing different applicant characteristics before making an approval decision. Manual assessment can be time-consuming and may involve inconsistent decision-making.

This project explores the use of machine learning to identify patterns in historical loan application records and automate the prediction of loan approval outcomes.

Project Objectives

- Explore and understand a loan application dataset.
- Clean and prepare the data for machine learning.
- Perform exploratory data analysis to identify relevant patterns.
- Apply feature engineering and preprocessing techniques.
- Train and compare multiple classification algorithms.
- Evaluate model performance using appropriate classification metrics.
- Develop and deploy an interactive loan prediction application.

Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Streamlit
- Joblib

Machine Learning Models

Three classification algorithms were implemented and compared:

1. Logistic Regression
2. Decision Tree Classifier
3. Random Forest Classifier

Logistic Regression was selected as the final model based on its overall evaluation performance.

Methodology

The project followed these major stages:

1. Data Collection: Loading the loan application dataset.
2. Data Exploration: Examining the dataset structure, distributions and relationships between variables.
3. Data Preprocessing: Preparing the data for machine learning, including handling relevant data quality issues.
4. Feature Engineering: Transforming applicant information into suitable model inputs.
5. Model Training: Training Logistic Regression, Decision Tree and Random Forest classifiers.
6. Model Evaluation: Comparing the models using accuracy, precision, recall, F1-score and confusion matrices.
7. Model Selection: Selecting Logistic Regression as the final model.
8. Deployment: Developing an interactive application using Streamlit.

Model Evaluation Results

The models were evaluated on a held-out test set of 123 records.

Model| Accuracy| Approval Precision| Approval Recall| Approval F1-score
Logistic Regression| 86.18%| 84.00%| 98.82%| 90.81%
Decision Tree| 73.98%| 81.93%| 80.00%| 80.95%
Random Forest| 81.30%| 83.70%| 90.59%| 87.01%

Selected Model: Logistic Regression

Logistic Regression achieved the highest accuracy and approval-class F1-score among the evaluated models.

It was therefore selected for the deployed application.

Application Features

- Interactive loan application input form.
- Machine learning-based loan approval prediction.
- Automated processing of applicant information.
- Prediction results displayed through a Streamlit interface.

Live Application

"Launch the Loan Eligibility Prediction App" (https://loan-eligibility-credit-risk-prediction-5egtgl9y4iu72h6hqgr6u7.streamlit.app/)

Repository

"View the GitHub Repository" (https://github.com/Excellight/loan-eligibility-credit-risk-prediction)

Limitations

This project uses historical loan approval outcomes as its target variable. Consequently, the model learns patterns associated with previous approval decisions.

It does not directly predict whether a borrower will repay a loan or default in the future because the dataset does not contain actual repayment or default outcomes.

The model's predictions should therefore be interpreted as estimates of historical loan approval patterns, not definitive measures of creditworthiness.

The model may also reflect biases or limitations present in the original dataset.

Future Improvements

Potential improvements include:

- Training with datasets containing actual loan repayment and default records.
- Exploring additional machine learning algorithms.
- Improving model evaluation and decision-threshold selection.
- Enhancing the user interface and prediction explanations.
- Introducing more comprehensive model monitoring and fairness evaluation.

Conclusion

This project demonstrates the application of supervised machine learning to loan approval prediction. Through data preprocessing, exploratory analysis, model comparison and deployment, it provides a practical demonstration of how machine learning can support data-driven decision-making.

Project Type: Machine Learning / Supervised Classification
Application Framework: Streamlit
Status: Completed and Deployed
