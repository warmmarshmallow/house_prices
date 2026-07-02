# House Price Prediction | Kaggle Competition

This project is my solution to Kaggle's **House Prices: Advanced Regression Techniques** competition.

**Competition:** :contentReference[oaicite:0]{index=0}

## Overview

The objective of this competition is to predict the final sale price of residential homes in Ames, Iowa. The dataset contains **79 explanatory features** describing nearly every aspect of each home, including property size, neighborhood, construction quality, age, garage information, basement characteristics, and many other housing attributes. The task is to build a regression model capable of accurately estimating house prices for unseen homes. :contentReference[oaicite:1]{index=1}

## Dataset

The competition provides:

- **train.csv**
  - 1,460 houses
  - 79 input features
  - SalePrice target values

- **test.csv**
  - 1,459 houses
  - Same input features
  - SalePrice removed for evaluation

The training and test sets contain a combined total of 2,919 residential properties. :contentReference[oaicite:2]{index=2}

## Project Pipeline

The workflow for this project consists of:

1. Exploratory Data Analysis (EDA)
2. Data Cleaning
3. Missing Value Imputation
4. Feature Engineering
5. Categorical Feature Encoding
6. Feature Scaling (where appropriate)
7. Model Training
8. Prediction and Kaggle Submission

## Techniques Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Data preprocessing
- Feature engineering
- Regression modeling

## Evaluation Metric

Submissions are evaluated using **Root Mean Squared Error (RMSE)** computed on the logarithm of predicted and actual house prices:

\[
RMSE=\sqrt{\frac1n\sum_{i=1}^{n}\left(\log(\hat y_i)-\log(y_i)\right)^2}
\]

Using the logarithm means that percentage errors are treated similarly regardless of whether the home is inexpensive or expensive. :contentReference[oaicite:3]{index=3}

## Learning Objectives

Through this project I practiced:

- Real-world data preprocessing
- Handling missing values
- Feature engineering
- Encoding categorical variables
- Regression techniques
- Model evaluation
- Machine learning workflow for structured/tabular datasets

## Result

**Best Kaggle Public Leaderboard Score:** **0.16910 (Log RMSE)**

## Future Improvements

Potential improvements include:

- More advanced feature engineering
- Hyperparameter optimization
- Cross-validation
- Ensemble learning
- Gradient Boosting models (XGBoost, LightGBM, CatBoost)
- Neural network regression
