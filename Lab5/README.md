# Lab 05: Multiple Linear Regression (User Satisfaction Prediction)

**Files:** [lab5.ipynb](./lab5.ipynb) | [05_Multiple_Linear_Regression.pdf](./05_Multiple_Linear_Regression.pdf)  
**Dataset:** `Synthetic_app_data.csv` (300 records)

## Overview
This lab builds and compares **Multiple Linear Regression (MLR)** and **Simple Linear Regression (SLR)** models in Python to predict an application's **User Satisfaction Score**. It evaluates how using all four available app metrics together compares against relying on a single correlated feature (`Number of Bugs Reported`).

## Tools & Libraries Used
* **Python** (Jupyter Notebook)
* **NumPy** — Numerical operations and 2D array formatting
* **Pandas** — Loading, inspecting, and cleaning tabular data
* **Matplotlib & Seaborn** — Pairplots, scatter plots, and regression line visualization
* **scikit-learn** — Train–test splitting (`train_test_split`), modeling (`LinearRegression`), and evaluation (`mean_absolute_error`, `mean_absolute_percentage_error`)

## What Was Done (Step-by-Step)
1. **Imported Libraries:** Loaded the required data science, visualization, and machine learning packages, and suppressed minor warnings.
2. **Loaded & Cleaned the Dataset:** Read `Synthetic_app_data.csv` (300 rows × 5 columns) into a Pandas DataFrame, checked for missing values (`0` nulls) and duplicates (`0` duplicates), and reviewed summary statistics (`.describe()`).
   * **Features:** `Average Response Time (s)` (0.51–2.98), `Number of Features` (5–49), `Number of Bugs Reported` (0–19), and `Training Hours Provided` (0.02–4.99).
   * **Target:** `User Satisfaction Score` (-15.93 to 155.33; mean: 76.99).
3. **Exploratory Data Analysis (EDA):** Generated a Seaborn `pairplot` to inspect feature distributions and correlations. `Number of Bugs Reported` showed a strong negative linear relationship with user satisfaction, while `Number of Features` showed a positive trend.
4. **Multiple Linear Regression (MLR):**
   * Used all 4 independent variables to predict `User Satisfaction Score`.
   * Split the data 80/20 (`test_size=0.2`, `random_state=435`), trained the model, and evaluated it on the test set using **MAE** and **MAPE**.
5. **Simple Linear Regression (SLR) Comparison:**
   * Selected `Number of Bugs Reported` as the sole predictor variable and plotted a scatter chart against `User Satisfaction Score`.
   * Split the data 80/20 (`test_size=0.2`, `random_state=42`), trained a new `LinearRegression` model, evaluated it with **MAE**, and plotted the fitted prediction line over the training and test sets.
6. **Interactive Prediction:** Added a prompt accepting a custom number of bugs reported, echoing the input value, reshaping it into a 2D NumPy array, and printing the predicted user satisfaction score.

## Results & Model Comparison

| Model | Features Used | Split | MAE | MAPE |
| :--- | :--- | :--- | :--- | :--- |
| **Multiple Linear Regression (MLR)** | All 4 features | 80/20 | **3.45** | **9.34%** |
| **Simple Linear Regression (SLR)** | `Number of Bugs Reported` only | 80/20 | 17.71 | — |

* **Key Takeaway:** The MLR model is significantly more accurate (average error of ~3.45 points vs. ~17.71 points for SLR) because combining all four features captures much more of the variation in user satisfaction than bugs alone.
* **Sample Interactive Prediction (SLR):**
  * **Input:** `6` bugs reported
  * **Predicted User Satisfaction Score:** `92.10`

## Key Concepts Applied
* **Multiple Linear Regression (MLR):** Extends simple linear regression to model the relationship between two or more independent variables and a single continuous target.
* **Pairplot:** A grid of scatter plots and histograms used during EDA to quickly spot linear relationships, correlations, and distributions across every pair of variables.
* **Mean Absolute Error (MAE):** The average absolute difference between actual and predicted values, measured in the same units as the target (lower is better).
* **Mean Absolute Percentage Error (MAPE):** Expresses the average prediction error as a percentage of the actual values (lower is better).