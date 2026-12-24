# Lab 04: Simple Linear Regression (House Price Prediction)

 **Files:** [lab4.ipynb](./lab4.ipynb) | [04_Linear_Regression.pdf](./04_Linear_Regression.pdf)
**Dataset:** `house_price_regression_dataset.csv` (1,000 records)

## Overview
This lab implements a **Simple Linear Regression** model in Python to predict house prices based on square footage. It walks through the complete end-to-end supervised learning workflow—from loading and exploring tabular data to training, evaluating, visualizing, and testing the model with custom user input.

## Tools & Libraries Used
* **Python** (Jupyter Notebook)
* **NumPy** — Numerical operations and 2D array formatting
* **Pandas** — Loading, inspecting, and manipulating the dataset
* **Matplotlib** — Creating scatter plots and visualizing the regression line
* **scikit-learn** — Train–test splitting (`train_test_split`), modeling (`LinearRegression`), and evaluation (`mean_squared_error`)

## What Was Done (Step-by-Step)
1. **Imported Libraries:** Loaded the required data science, plotting, and machine learning packages, and suppressed minor warnings for cleaner output.
2. **Loaded & Explored the Dataset:** Read `house_price_regression_dataset.csv` into a Pandas DataFrame and inspected the last 7 rows (`.tail(7)`) along with summary statistics (`.describe()`).
   * *Dataset scope:* 1,000 housing records featuring columns for square footage, bedrooms, bathrooms, year built, lot size, garage size, neighborhood quality, and house price.
   * *Key ranges:* `Square_Footage` spans **503 to 4,999 sq ft**; `House_Price` spans roughly **$111,627 to $1,108,237** (mean: ~$618,861).
3. **Defined Variables:** Separated the input feature (`Square_Footage`, formatted as a 2D DataFrame `X`) from the target variable (`House_Price`, `y`).
4. **Exploratory Data Visualization:** Plotted a scatter chart of **Square Footage (sq ft)** vs. **House Price ($)** to confirm a strong, positive linear relationship before modeling.
5. **Train–Test Split & Model Training:** Split the data into **70% training** and **30% testing** sets (`test_size=0.3`, `random_state=42` for reproducibility), then initialized and fitted a `LinearRegression` model on the training set.
6. **Generated Predictions:** Used the trained model to predict house prices for the unseen 30% test set.
7. **Evaluated Model Performance:** Calculated the **Mean Squared Error (MSE)** comparing actual test prices against predicted prices (`mean_squared_error(test_y, pred)`).
8. **Visualized the Regression Line:** Plotted the training set (blue), actual test set (red), and the fitted prediction line (green) on the same chart to verify how closely the line tracks the data.
9. **Interactive Prediction:** Added a prompt allowing users to enter a custom square footage value, echoing the entered input, reshaping it into a 2D NumPy array, and outputting the estimated house price formatted as currency.

## Results & Sample Output
* **Mean Squared Error (MSE):** `1,085,153,098.07` *(Root Mean Squared Error ≈ `$32,941.66`)*
* **Sample Interactive Prediction:**
  * **Input:** `4,098 sq ft`
  * **Predicted House Price:** `$876,299.02`

## Key Concepts Applied
* **Simple Linear Regression:** Models the relationship between one independent variable and one continuous dependent variable using a straight line of best fit ($y = mx + b$).
* **Independent ($X$) vs. Dependent ($y$) Variables:** $X$ is the predictor (`Square_Footage`), and $y$ is the continuous outcome being predicted (`House_Price`).
* **Train–Test Split:** Holds back a portion of the dataset (30%) during training so the model's accuracy can be fairly evaluated on unseen data.
* **Mean Squared Error (MSE):** Measures the average of the squared differences between actual and predicted values; squaring penalizes larger errors more heavily, so lower values indicate a better fit.