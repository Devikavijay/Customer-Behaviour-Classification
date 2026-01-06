# Capstone Project : Customer Behaviour Classification using Machine Learning

#### Project Overview:

This project focuses on predicting whether a customer will purchase a product based on demographic and behavioral features. Multiple machine learning models are trained and evaluated to identify the best-performing classifier. The final model is deployed using a Tkinter-based GUI, enabling real-time predictions through a user-friendly interface.

This project demonstrates a complete machine learning lifecycle — from data exploration to deployment — making it suitable as a capstone project for data science roles.

#### Dataset Description:

Dataset contains information about 400 customers

#### Features include:

User ID (removed during preprocessing)

Gender

Age

Estimated Salary

Target variable:

Purchased (0 = Not Purchased, 1 = Purchased)

#### Exploratory Data Analysis (EDA)

The following analysis was performed to understand data patterns and relationships:

Checked dataset structure, data types, and statistical summary

Verified absence of missing values

Encoded categorical variable (Gender) into numerical format

Visualized relationships using:

Correlation heatmap

Gender vs Purchase count plot

Age distribution plot

Pair plots for feature interactions

##### These visualizations helped identify feature influence on customer purchase behavior.

#### Data Preprocessing

Dropped irrelevant feature (User ID)

Converted categorical values into numerical format

Split dataset into input features (X) and target variable (y)

Applied StandardScaler to normalize numerical features

Performed train-test split to evaluate model generalization

#### Machine Learning Models Implemented

The following models were trained and evaluated:

Logistic Regression

Random Forest Classifier

Support Vector Machine (SVM)

##### To ensure fair comparison:

Cross-validation was applied

Model performance scores were stored and compared systematically

 The model with the highest cross-validation score was selected for deployment.

#### Model Deployment (End-to-End)

Deployed the best-performing model using Tkinter

Built a GUI application that:

Accepts user inputs (Age, Gender, Salary)

Applies the same preprocessing pipeline

Displays real-time purchase prediction

This converts the ML model into a usable desktop application, showcasing real-world deployment capability.

#### Key Skills Demonstrated

Exploratory Data Analysis (EDA)

Feature encoding and scaling

Model training and evaluation

Cross-validation and model comparison

Machine learning deployment

GUI development using Tkinter

End-to-end ML workflow implementation

#### Tech Stack

Programming Language: Python

Libraries:

Pandas, NumPy

Matplotlib, Seaborn

Scikit-learn

Tkinter
