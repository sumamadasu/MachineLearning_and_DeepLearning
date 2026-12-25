# Lab 08: SLR vs. MLR Comparison (Energy Consumption)

**Files:** [lab8.ipynb](./lab8.ipynb) | [08_SLR_vs_MLR_Comparison.pdf](./08_SLR_vs_MLR_Comparison.pdf)  
**Dataset:** `Energy_data.csv` (244 original records → 219 cleaned records)

## Overview
This lab builds and compares **Simple Linear Regression (SLR)** and **Multiple Linear Regression (MLR)** models in Python to predict building **Energy Consumption (kWh)**. It evaluates whether combining **Average Daily Temperature** and **Daily Sunlight Hours** significantly improves prediction accuracy over relying on temperature alone.

## Tools & Libraries Used
* **Python** (Jupyter Notebook)
* **Pandas** — Loading, cleaning, and inspecting tabular data
* **Matplotlib & Seaborn** — Pairplots, scatter plots, regression line, and actual-vs-predicted comparison chart
* **scikit-learn** — Train–test splitting (`train_test_split`), modeling (`LinearRegression`), and evaluation (`mean_squared_error`, `mean_absolute_error`, `mean_absolute_percentage_error`)

## What Was Done (Step-by-Step)
1. **Imported Libraries:** Loaded the required data science, visualization, and machine learning packages, and suppressed minor warnings.
2. **Loaded & Cleaned the Dataset:** Read `Energy_data.csv` (244 rows × 6 columns), dropped rows with missing values (`3` in temperature, `2` in occupants, `1` in energy consumption), and removed **19 duplicate records**, leaving **219 clean rows**.
   * **Numeric Features:** `Avg_Daily_Temperature_Celsius` (0.20–39.48 °C), `Daily_Sunlight_Hours` (0.38–34.75), `Number_of_Occupants` (1.13–10.00), `Total_Floor_Area_sqm` (50.11–495.65 sqm).
   * **Categorical Feature:** `Building_Type` (Commercial, Industrial, Residential).
   * **Target:** `Energy_Consumption_kWh` (9.39–377.83 kWh; mean: 192.99 kWh).
3. **Exploratory Data Analysis (EDA):** Generated a Seaborn `pairplot` to inspect variable distributions and pairwise relationships.
4. **Simple Linear Regression (SLR):**
   * Used `Avg_Daily_Temperature_Celsius` as the sole predictor variable.
   * Split the data (`test_size=0.19`, `random_state=435`), trained the model, evaluated it on training MSE and test MAE, and plotted the fitted regression line over the training and test sets.
5. **Multiple Linear Regression (MLR):**
   * Used both `Daily_Sunlight_Hours` and `Avg_Daily_Temperature_Celsius` as predictors.
   * Split the data using the exact same `test_size=0.19` and `random_state=435` for a fair comparison, trained the model, and evaluated it using training MSE, test MAE, and test MAPE.
6. **Model Comparison:** Plotted actual vs. predicted energy consumption for both models against a red dashed perfect-prediction reference line and printed a side-by-side MAE comparison.

## EDA Observations (Pairplot)
* **Relationship with Target (`Energy_Consumption_kWh`):**
  * `Avg_Daily_Temperature_Celsius`: Positive linear correlation—higher temperatures correspond to higher energy consumption.
  * `Daily_Sunlight_Hours`: Strong positive linear correlation—more sunlight hours correspond to higher energy consumption.
  * `Number_of_Occupants` & `Total_Floor_Area_sqm`: No clear linear relationship; points are randomly scattered against energy consumption.
* **Multicollinearity Check:** `Avg_Daily_Temperature_Celsius` and `Daily_Sunlight_Hours` appear randomly scattered against each other with no clear correlation, meaning there is no multicollinearity issue between the two selected predictors.
* **Variable Distributions:** `Energy_Consumption_kWh` follows a roughly normal (bell-shaped) distribution, while the independent numeric features are mostly uniformly distributed across their ranges.

## Results & Model Comparison

| Model | Features Used | Train MSE | Test MAE | Test MAPE |
| :--- | :--- | :---: | :---: | :---: |
| **Simple Linear Regression (SLR)** | `Avg_Daily_Temperature_Celsius` | 4,143.05 | 60.66 kWh | — |
| **Multiple Linear Regression (MLR)** | `Daily_Sunlight_Hours`, `Avg_Daily_Temperature_Celsius` | **114.89** | **8.54 kWh** | **5.47%** |

* **SLR Equation:** $\text{Energy Consumption} = 3.5973 \times (\text{Temp}) + 123.4880$

## Conclusion
In the Actual vs. Predicted scatter plot, the **SLR predictions (blue)** are widely scattered away from the red dashed perfect-prediction line (MAE of `60.66 kWh`), showing that temperature alone is not sufficient to predict energy consumption accurately. The **MLR predictions (green)** cluster tightly along the reference line (MAE of `8.54 kWh`, MAPE of `5.47%`), demonstrating that combining both correlated features captures the underlying pattern far more effectively.