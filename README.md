
Subscription Prediction Machine Learning Project
This project aims to predict whether a customer will subscribe to a bank term deposit based on a variety of marketing and demographic factors. By using historical data from Portuguese banking marketing campaigns, the project implements several machine learning classifiers to identify potential subscribers effectively.

Project Overview
The project follows a standard data science pipeline to solve a binary classification problem. The primary goal is to optimize marketing efforts by targeting clients who are most likely to subscribe.

Key Features
Exploratory Data Analysis (EDA): Visualization of customer demographics (age, job, education) and campaign outcomes using seaborn and matplotlib.

Feature Engineering: Handling categorical data and preprocessing features for optimal model performance.

Multiple Model Implementation: Comparison of different algorithms, including the LGBMClassifier (Light Gradient Boosting Machine).

Performance Metrics: Evaluation using Precision, Recall, F1-score, and Confusion Matrices to ensure model reliability.

Technical Stack
Language: Python

Libraries: * pandas and numpy for data manipulation

scikit-learn for machine learning tools

matplotlib and seaborn for data visualization

lightgbm for high-performance gradient boosting

Dataset Information
The project utilizes the Portuguese Banking Dataset (Portuguese_banking.csv).

Target Variable (y): Indicates if the client subscribed to a term deposit ("yes" or "no").

Attributes: Includes age, job, marital status, education, credit default, housing loan status, and contact duration.

Installation & Usage
Install Dependencies:
Use the provided requirements.txt to install necessary libraries:

Bash

pip install -r requirements.txt
Run the Analysis:
Open and execute the Jupyter Notebook to see the step-by-step implementation:

Bash

jupyter notebook "Subscribtion prediction.ipynb"
Results
The model implementations, specifically the LightGBM classifier, provide detailed classification reports showing the precision and recall for both subscribers and non-subscribers, allowing for data-driven marketing decisions.
