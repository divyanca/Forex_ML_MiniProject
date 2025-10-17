🌍 Exchange Rate Prediction using Machine Learning
📘 Overview

This project applies machine learning techniques to analyze and predict foreign exchange rates based on historical data.
Using the dataset Exchange_Rate_Info.csv, we train and evaluate predictive models to forecast future exchange rates.

🧩 Project Structure
├── ML_project (1).ipynb      # Main Jupyter notebook (data analysis, model training, evaluation)
├── Exchange_Rate_Info.csv    # Dataset containing historical exchange rate data
├── README.md                 # Project documentation (this file)

🚀 Features

Data loading and preprocessing

Exploratory data analysis (EDA)

Feature selection and scaling

Model training and comparison

Performance visualization and evaluation metrics

Prediction for future exchange rates

🧠 Machine Learning Techniques

Linear Regression

Random Forest Regressor

Decision Tree Regressor

XGBoost / Gradient Boosting (if included)

Each model is trained and compared based on accuracy metrics like MAE, RMSE, and R² score.

📊 Dataset Description

File: Exchange_Rate_Info.csv

Column	Description
Date	Date of observation
Currency	Currency name/code
Exchange_Rate	Exchange rate value vs base currency (e.g., INR/USD)
...	Additional features like inflation, interest rate, etc. (if applicable)
⚙️ Requirements

Install dependencies using:

pip install pandas numpy matplotlib scikit-learn xgboost

▶️ How to Run

Open the notebook in Jupyter or VS Code:

jupyter notebook "ML_project (1).ipynb"


Run all cells sequentially.

The notebook will output visualizations and model performance metrics.

📈 Results

Compares multiple regression models

Visualizes model accuracy and prediction trends

Highlights the best-performing model for forecasting
