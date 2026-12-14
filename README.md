# Mushroom Edibility Classification and Regression Analysis

This project presents an end-to-end Machine Learning pipeline to classify wild mushrooms as either edible (e) or poisonous (p) based on their physical, structural, and environmental characteristics.

In addition, we map this classification task to a linear regression model to evaluate numeric metrics (MAE, MSE, R-squared) and interpret feature coefficients to uncover the strongest predictors of mushroom toxicity and safety.

---

## Table of Contents
1. Project Overview
2. Dataset Details
3. Preprocessing and Feature Engineering
4. Baseline and Tuned Classifiers
5. Linear Regression Interpretation
6. Setup and Execution

---

## 1. Project Overview
Identifying whether a wild mushroom is poisonous is a critical task. This project approaches this by:
- Preprocessing the raw categorical and numerical attributes.
- Implementing and comparison-testing seven distinct classifiers.
- Utilizing Grid Search CV to optimize parameters for Random Forest, KNN, and Support Vector Machine models.
- Training a Linear Regression model on binary-mapped targets to quantify and visualize feature importance using coefficients.

---

## 2. Dataset Details
The dataset consists of categorical and numeric elements describing mushroom properties:
- Features include: cap shape, cap surface, cap color, bruises, odor, gill spacing, stalk surface, spore print color, and habitat.
- Target (class): 'e' (Edible) mapped to 0, and 'p' (Poisonous) mapped to 1.

---

## 3. Preprocessing and Feature Engineering
- Imputation: Handled missing features in attributes (such as 'odor', 'stalk-root', and 'ring-type') using most-frequent strategy imputation.
- Encoding: Applied OneHotEncoding with robust handling of unknown values for categorical features.
- Scaling: Standardized numerical attributes (such as 'number_of_bruises' and 'ring-number') using StandardScaler.
- Transformer Pipeline: Encapsulated data transformers inside a ColumnTransformer to protect against training-validation leakage.

---

## 4. Baseline and Tuned Classifiers
Multiple classification models were trained and verified on a 20% validation split. The achieved validation accuracies are:
- Logistic Regression: 100.0%
- KNN: 100.0%
- Decision Tree: 100.0%
- Random Forest: 100.0%
- Support Vector Classifier (SVC): 100.0%
- Naive Bayes: 99.28%
- AdaBoost: 99.43%

GridSearchCV was utilized to verify optimal parameters, yielding best-performing configurations for the estimators.

---

## 5. Linear Regression Interpretation
By converting targets to numeric targets (Edible = 0, Poisonous = 1), a Linear Regression model was fit to analyze feature impact:
- Validation Metrics:
  - Mean Absolute Error (MAE): 0.0000
  - Mean Squared Error (MSE): 0.0000
  - R-squared (R2): 1.0000

### Top Diagnostic Features
- Positive Coefficients (Strongest Indicators of Poison):
  1. Spore print color green (coefficient ~ +0.928)
  2. Odor pungent (coefficient ~ +0.769)
  3. Odor creosote (coefficient ~ +0.574)

- Negative Coefficients (Strongest Indicators of Edibility):
  1. Ring-type flaring (coefficient ~ -0.982)
  2. Spore print colors black, brown, and purple (coefficients ~ -0.464)
  3. Odor almond (coefficient ~ -0.391)

---

## 6. Setup and Execution
1. Ensure 'train.csv' and 'test.csv' are loaded in the working directory.
2. Run the notebook sequentially to preprocess data, train models, generate metrics, and output final predictions to 'submission.csv'.
