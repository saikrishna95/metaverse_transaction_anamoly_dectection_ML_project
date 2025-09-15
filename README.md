# Predicting Transaction Risk Levels in the Metaverse
 
This project focuses on developing a robust machine learning model to predict transaction risk levels within the metaverse environment. The study emphasizes the use of Gaussian Naive Bayes to strike a balance between accuracy and generalization, addressing existing issues of overfitting found in other models. The goal is to enhance the security and reliability of digital transactions in the metaverse.

## Table of Contents  
- [Overview](#overview)  
- [Problem Statement](#problem-statement)  
- [Dataset](#dataset)  
- [Tools and Technologies](#tools-and-technologies)  
- [Project Structure](#project-structure)  
- [Methods](#methods)  
- [Key Insights](#key-insights)  
- [Dashboard](#dashboard)  
- [How to Run This Project](#how-to-run-this-project)  
- [Results and Conclusion](#results-and-conclusion)  
- [Future Work](#future-work)  
- [Author & Contact](#author--contact)  

## Overview  
The metaverse, integrating augmented reality (AR), virtual reality (VR), and blockchain, is an emerging platform for digital interaction and commerce. Securing transactions in this space is vital to maintain user trust and prevent fraud. This project leverages real-world metaverse transaction data to build and evaluate machine learning models aimed at predicting risky transactions and preventing digital fraud.

## Problem Statement  
Existing models such as Random Forest and Logistic Regression demonstrate high accuracy but suffer from overfitting, which reduces their ability to generalize on new data. There is limited research specifically targeting transaction risk prediction in the metaverse using empirical data. This project aims to fill this gap by developing a model with both high accuracy and strong generalization capabilities.

## Dataset  
- **Source:** Open MetaVerse Initiative (Kaggle)  
- **Dataset Size:** Over 78,000 metaverse transactions  
- **Features:** Transaction type, location, user behavior metrics, risk assessments, transaction amount, session duration, and others  
- **Characteristics:** Contains categorical and numerical variables, some missing values, and imbalanced classes  

## Tools and Technologies  
- Python (for data preprocessing, modeling)  
- Machine Learning libraries (scikit-learn, imbalanced-learn for SMOTE)  
- Statistical and Visualization tools (pandas, matplotlib, seaborn)  
- PCA for dimensionality reduction  
- SMOTE for class balancing  

## Project Structure  
- Data Preprocessing: Cleaning, handling missing data, encoding, and scaling  
- Feature Selection: Using correlation matrices and exploratory data analysis (EDA)  
- Model Training and Evaluation: Including Logistic Regression, Decision Tree, Random Forest, K-Nearest Neighbors, and Gaussian Naive Bayes  
- Model Tuning: Employing PCA and cross-validation  
- Final Model Selection: Gaussian Naive Bayes for balanced performance  

## Methods  
- Missing Data Imputation  
- One-Hot Encoding for categorical variables  
- Standardization for numeric features  
- Synthetic Minority Over-Sampling Technique (SMOTE) for balanced training data  
- Principal Component Analysis (PCA) for dimensionality reduction with 91% variance retained  
- Cross-validation for model evaluation using accuracy and F1 score  

## Key Insights  
- High transaction amounts (300 to 700 range) are frequent in high-risk cases  
- Several models showed perfect or near-perfect accuracy but suffered from overfitting  
- Gaussian Naive Bayes, though slightly less accurate, demonstrated superior generalization and balanced F1 score of 94.62%  
- Outliers and skewness exist in transaction types and amounts, influencing model training and evaluation  

## Dashboard  
(Not included in the report; assumed to be a future extension or interactive visualization tool for transaction risk insights)

## How to Run This Project  
1. Clone the repository or download the project files.  
2. Ensure Python and required libraries are installed (scikit-learn, pandas, numpy, imbalanced-learn).  
3. Load the metaverse transaction dataset from the specified source.  
4. Run data preprocessing scripts: handling missing data, encoding categorical variables, scaling features.  
5. Apply SMOTE to balance the classes.  
6. Perform PCA for dimensionality reduction.  
7. Train the Gaussian Naive Bayes classifier with cross-validation.  
8. Evaluate the model performance using accuracy and F1 score metrics.  
9. Use the trained model to predict transaction risk levels.  

## Results and Conclusion  
- The Gaussian Naive Bayes model achieved a cross-validation accuracy of 94.63% and F1-score of 94.62%, outperforming other models in terms of avoiding overfitting and maintaining generalization.  
- Although some models reached perfect training accuracy, they lacked practical reliability due to overfitting.  
- The final model provides a credible tool for financial institutions and digital platforms to assess transaction risks effectively, reducing fraud and enhancing security in the metaverse.  

## Future Work  
- Address imbalanced class issues further to improve model accuracy.  
- Explore hybrid models combining Naive Bayes with other machine learning techniques.  
- Validate the model on larger and more diverse datasets to confirm its generalizability.  
- Develop interactive dashboards for real-time transaction risk monitoring.  

## Author & Contact  
Name: Sai Krishna Sajjanam  
Email : sai.newmailbox@gmail.com
