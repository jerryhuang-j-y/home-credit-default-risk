# Gradient Boosting Model - Home Credit Default Risk

data scoure: https://www.kaggle.com/competitions/home-credit-default-risk/data

## Theory needed

● Binary classification.
● Train/validation/test split.
● Cross-validation. 
● ROC curve and AUC. 
● Precision, recall, F1-score. 
● Class imbalance. 
● Missing value treatment. 
● Categorical encoding. 
● Gradient boosting decision trees. 
● Regularization. 
● Feature importance. 
● Data leakage. 
● Hyperparameter tuning.

## Expected outputs 

● Missing value summary. 
● Target distribution chart. 
● Correlation heatmap for selected variables. 
● Baseline model AUC. 
● Cross-validation AUC. 
● Out-of-sample AUC. 
● ROC curve. 
● Precision-recall curve. 
● Confusion matrix. 
● Feature importance chart. 
● SHAP summary plot. 
● Model comparison table: logistic regression vs random forest vs LightGBM / XGBoost / 
CatBoost. 
● Kaggle submission file. 

## High-level project guide 
1. Load
 
data: start with application_train.csv only. 

2. EDA:

inspect target imbalance, missing values, variable types, and distributions. 

3. Preprocess
 
data: handle missing values, encode categoricals, remove obvious leakage. 

4. Build baseline
 
model: logistic regression or simple LightGBM. 

5. Improve
 
model: add cross-validation, feature engineering, and hyperparameter tuning. 

6. Interpret model:

analyze feature importance, SHAP values, ROC-AUC, and error cases. 

## Things students should look at 

● Which features are most predictive? 
● Does adding secondary tables improve AUC? 
● How does LightGBM compare with logistic regression? 
● Are some variables leaking information? 
● How does class imbalance affect threshold choice? 
● Is the model stable across validation folds? 
● What types of customers are most often misclassified?