# Lab 06: Logistic Regression (Network Intrusion Detection)

**Files:** [lab6.ipynb](./lab6.ipynb) | [06_Logistic_Regression.pdf](./06_Logistic_Regression.pdf)  
**Dataset:** `Wednesday-workingHours.pcap_ISCX.csv` *(CIC-IDS2017 — 610,733 cleaned records)*

> **Note on Dataset:** If `Wednesday-workingHours.pcap_ISCX.csv` is not included in this repository due to GitHub's file size limits, download it from the official CIC-IDS2017 dataset and place it in this folder before running the notebook.

## Overview
This lab implements a binary **Logistic Regression** classifier in Python to detect malicious network traffic. Using flow-based network features and one-hot encoded destination ports, the model distinguishes between **Benign (`0`)** and **Attack (`1`)** traffic and evaluates performance using **Recall** and a **Confusion Matrix**.

## Tools & Libraries Used
* **Python** (Jupyter Notebook)
* **Pandas** — Loading, cleaning, inspecting, and transforming tabular data
* **Matplotlib & Seaborn** — Plotting the confusion matrix heatmap
* **scikit-learn** — Train–test splitting (`train_test_split`), categorical encoding (`OneHotEncoder`), modeling (`LogisticRegression`), and evaluation (`recall_score`, `confusion_matrix`)

## What Was Done (Step-by-Step)
1. **Imported Libraries:** Loaded the required data processing, visualization, and machine learning packages, and suppressed minor warnings.
2. **Loaded & Cleaned the Dataset:** Read `Wednesday-workingHours.pcap_ISCX.csv` (79 original columns), dropped rows with missing values (`.dropna()`), and removed **80,962 duplicate records**, leaving **610,733 rows**.
3. **Target Encoding & Exploration:** Stripped extra whitespace from column names, mapped `Label` values into a binary target column (`BENIGN` → `0`, all other traffic → `1`), and inspected sample rows (`.head()`), summary statistics (`.describe()`), and column names.
   * **Benign (`0`):** `416,977` records
   * **Attack (`1`):** `193,756` records
4. **Feature Engineering (Port Categorization & One-Hot Encoding):** Grouped `Destination Port` into five nominal categories (`HTTP` = 80, `HTTPS` = 443, `DNS` = 53, `SSH` = 22, and `Other`). Applied `OneHotEncoder(sparse_output=False, drop='first')` to convert them into binary columns (`Port_Category_HTTP`, `Port_Category_HTTPS`, `Port_Category_Other`, `Port_Category_SSH`) while avoiding multicollinearity.
5. **Train–Test Split & Model Training:** Selected 7 features (`Flow Duration`, `Total Fwd Packets`, `SYN Flag Count`, plus the 4 encoded port columns), split the data **70% training / 30% testing** (`test_size=0.3`, `random_state=42`), and trained a `LogisticRegression(max_iter=1000)` model.
6. **Evaluation & Visualization:** Generated predictions on the test set (`183,220` records), calculated the **Recall Score**, and plotted a **Confusion Matrix** heatmap.

## Results
* **Recall Score:** `0.7727` *(77.27%)*

### Confusion Matrix (Test Set)

| | Predicted: Benign (`0`) | Predicted: Attack (`1`) |
| :--- | :---: | :---: |
| **Actual: Benign (`0`)** | **121,457** *(TN)* | 3,709 *(FP)* |
| **Actual: Attack (`1`)** | 13,196 *(FN)* | **44,858** *(TP)* |

## Key Concepts Applied
* **Logistic Regression:** A supervised classification algorithm that predicts the probability of a binary outcome (e.g., benign vs. malicious traffic).
* **One-Hot Encoding:** Converts nominal categorical text values into binary (`0`/`1`) columns so machine learning algorithms can process them without assuming an artificial numerical order. Using `drop='first'` prevents redundant columns (multicollinearity).
* **Recall (Sensitivity):** Measures the proportion of actual positive cases (attacks) that the model correctly identifies—especially important in intrusion detection where missed attacks (false negatives) carry high risk.
* **Confusion Matrix:** A table comparing actual vs. predicted classes, breaking results into True Negatives (TN), False Positives (FP), False Negatives (FN), and True Positives (TP).