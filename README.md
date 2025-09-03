# Telecom Customer Churn Prediction (CRISP-DM + Streamlit Deployment)

This project focuses on predicting customer churn in the telecom sector using machine learning techniques. It follows the CRISP-DM methodology end-to-end and provides an interactive Streamlit application for deployment.

---

## Project Overview

In the highly competitive telecom industry, retaining customers is crucial. The goal of this project is to:

* Identify key factors contributing to customer churn.
* Build predictive models to classify customers as likely to churn or stay.
* Provide business insights to help design retention strategies.
* Deploy the best performing model in an easy-to-use Streamlit web app.

---

## CRISP-DM Phases

1. **Business Understanding** – goals, KPIs, and cost of churn.
2. **Data Understanding** – dataset structure, class imbalance, missing values.
3. **Data Preparation** – cleaning, encoding, scaling, handling imbalance.
4. **Modeling** – trained several models including Logistic Regression, Random Forest, XGBoost, AdaBoost, Gradient Boosting (GBM), Decision Tree, SVM, KNN Classifier, and Artificial Neural Networks (ANN).
5. **Evaluation** – metrics (Accuracy, Precision, Recall, F1, ROC-AUC, PR-AUC) and SHAP explainability.
6. **Deployment** – the best performing model, Gradient Boosting (GBM), was deployed using Streamlit.

---

## Results

* GBM achieved the best overall performance and was selected for deployment.
* Other models such as Random Forest, XGBoost, AdaBoost, Decision Tree, SVM, KNN, and ANN were evaluated and compared.
* Key features: contract type, monthly charges, tenure, and internet service.
* Evaluation results and visualizations are available in the reports folder.

---

## Streamlit Deployment

The final model is deployed as a Streamlit app where users can:

* Upload customer data (CSV).
* Enter customer attributes manually.
* Get real-time predictions with churn probability.
