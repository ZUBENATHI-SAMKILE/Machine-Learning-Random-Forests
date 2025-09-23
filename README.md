# Introduction to Machine Learning – Random Forest Exercise

This notebook is part of the **Introduction to Machine Learning** course.  
It demonstrates how to build and evaluate models using **Decision Trees** and **Random Forests** on housing price prediction data.

## 📘 Overview
We worked with the **Iowa Housing Dataset** (`train.csv`) to predict home sale prices.  
The workflow included:
1. **Data Preparation**
   - Loaded dataset with `pandas`
   - Selected features:  
     `LotArea, YearBuilt, 1stFlrSF, 2ndFlrSF, FullBath, BedroomAbvGr, TotRmsAbvGrd`
   - Defined target variable (`SalePrice`)
   - Split into training and validation sets using `train_test_split`

2. **Decision Tree Regressor**
   - Trained a baseline Decision Tree model
   - Tuned `max_leaf_nodes` to reduce error
   - Compared **MAE** (Mean Absolute Error) values:
     - Without tuning: **29,653**
     - With best tuning: **27,283**

3. **Random Forest Regressor**
   - Implemented `RandomForestRegressor` from `sklearn.ensemble`
   - Achieved **Validation MAE: 21,857**, improving over Decision Trees

## Key Skills Learned
- Splitting datasets into **train** and **validation** sets
- Implementing **Decision Trees** with hyperparameter tuning
- Using **Random Forests** for better accuracy
- Evaluating models with **Mean Absolute Error (MAE)**
- Understanding why ensemble methods outperform single models

### Acknowledgments
This exercise is part of Kaggle Learn’s **Intro to Machine Learning** course.  
