# Real Estate Price Prediction

## Overview

This project builds a machine learning model to predict residential property prices using historical housing data. The solution is designed to be **interpretable** and **robust**, following a standard end-to-end data science workflow.

The project is suitable as a **portfolio case study** demonstrating applied regression modeling, feature engineering, evaluation, and production considerations.

---

## Business Problem

Accurate property valuation is essential for buyers, sellers, investors, and real estate professionals. Manual pricing approaches are often inconsistent and subjective, especially in diverse housing markets.

**Objective:**
Predict the sale price of residential properties using property attributes such as size, quality, location, and age.

**Evaluation Metric:**
Mean Absolute Error (MAE) is used because it reflects the average prediction error in monetary terms, making results easy to interpret by non-technical stakeholders.

---

## Dataset Description

The dataset contains historical housing transactions with features covering:

* Property size (e.g., living area, lot size)
* Structural attributes (bedrooms, bathrooms, floors)
* Quality and condition indicators
* Location-related variables (zipcode, latitude, longitude)
* Temporal attributes (year built, renovation year)

**Target Variable:**

* `price`: Sale price of the property

The target variable is right-skewed, which is typical in real estate data due to the presence of high-value properties.

---

## Exploratory Data Analysis (EDA)

Key insights from exploratory analysis include:

* Strong right skew in property prices
* Positive correlation between price and features such as living area, grade, and location quality
* Presence of high-value outliers that represent legitimate luxury properties rather than data errors

### Target Transformation

A logarithmic transformation was applied to the target variable to:

* Reduce skewness
* Stabilize variance
* Improve linear model assumptions

Predictions are converted back to original price units for evaluation and interpretation.

---

## Data Preprocessing

All preprocessing steps are implemented using a **scikit-learn** to ensure reproducibility and prevent data leakage.

Preprocessing steps include:

* The dataset was complete in itself so imputation wasn't applied
* There are not categorical varioables
* Feature scaling where required for regularized models

---


## Modeling Approach

The following models were evaluated:

* **Baseline Model:** Mean price predictor
* **Linear Regression**
* **Lasso Regression** (L1 regularization)
* **Decision Tree Regressor** 

### Model Selection

Decision Tree performed best among the three models evaluated but wasn't selected as a result of potential overfitting

Linear Regression was selected as the final model due to:

* Lower MAE compared to alternatives
* Stable coefficient estimates
* Better bias–variance tradeoff

Hyperparameters were tuned using cross-validated grid search.

---

## Model Evaluation

* Evaluation metric: **Mean Absolute Error (MAE)**
* MAE is reported in original currency units $121870.88
* Training and test errors are comparable, indicating good generalization
Training: 0.7487, Test set: 0.7459

### Residual Analysis

Residual diagnostics show:

* No strong systematic patterns
* Mild heteroscedasticity at higher price levels (expected in real estate data)
* No consistent over- or under-prediction bias

---

## Interpretability

Because the final model is linear, coefficients are directly interpretable.

Key drivers of price include:

* Living area (positive impact)
* Construction grade
* Location-related features

These results align with domain expectations and support stakeholder trust.


---

## Limitations and Future Work

**Limitations:**

* Linear models may not capture complex non-linear relationships
* Location effects are represented categorically rather than spatially

**Future Improvements:**

* Experiment with boosting models
* Incorporate spatial clustering or geospatial features
* Include macroeconomic or temporal market indicators

---

## Conclusion

This project demonstrates a structured application of the data science workflow to a real-world regression problem. The solution balances interpretability, performance, and production considerations.

---

## Author

Taiwo Olaniyi Toheeb
