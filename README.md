# TechTrek Capstone Project - Model 5

## Project Overview

This project focuses on predicting order revenue using the Olist e-commerce dataset.

## Model

Four regression models were tested:

- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor
- KNN Regressor

The Random Forest model achieved the best initial performance and was further improved using hyperparameter tuning.

## Final Model

The final model is a Tuned Random Forest Regressor.

### Performance

- MAE: 72.72
- RMSE: 200.28
- R²: 0.253

## Key Findings

- Most orders have relatively low revenue.
- Orders with more items generally generate higher revenue.
- Revenue varies across customer states.
- The model performs better on typical orders than extreme high-revenue orders.
- Random Forest performed better than the other tested models.

## Project Structure

```text
capstone_project/
│
├── data/
│   └── clean_orders.csv
│
├── notebook/
│   └── Capstone_Model5_Analysis.ipynb
│
├── model/
│   └── best_model.pkl
│
├── visuals/
│   ├── 01_revenue_distribution.png
│   ├── 02_revenue_by_quantity.png
│   ├── 03_revenue_by_state.png
│   ├── 04_revenue_by_month.png
│   ├── 05_model_comparison.png
│   ├── 06_actual_vs_predicted.png
│   ├── 07_feature_importance.png
│   └── 08_prediction_errors.png
│
└── reports/
    └── model_comparison.csv



    
