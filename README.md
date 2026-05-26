# Flight Delay Analytics & Prediction

## Overview
This project provides a comprehensive data-driven analysis of airline flight delays from 2015 to 2017. By performing Exploratory Data Analysis (EDA) and implementing predictive modeling, this project aims to uncover the hidden patterns behind flight delays, seasonal volatility, and carrier reliability.

---

## 🚀 Key Highlights
- **Exploratory Data Analysis (EDA):** Investigated three years of flight data to identify correlations between flight timing, carrier operations, and delay causes.
- **Data Preprocessing:** Handled significant missing values and feature engineering (e.g., extracting `DAY_OF_WEEK`, calculating aggregate delay metrics).
- **Predictive Modeling:** Developed a classification model using **LightGBM** to predict the likelihood of flight delays (on-time vs. delayed).
- **Performance Evaluation:** Validated model efficacy using confusion matrices and classification metrics.

---

## 🛠 Tech Stack
* **Language:** Python
* **Data Manipulation:** Pandas, NumPy
* **Visualization:** Matplotlib, Seaborn
* **Machine Learning:** LightGBM, Scikit-Learn

---

## 📊 Model Performance
The LightGBM model was trained to classify flights as "On-Time" or "Delayed". The following confusion matrix summarizes the classification results:

![Confusion Matrix](images/confusion_matrix.png) *(Note: Replace this with the actual path to your saved image)*

| Class | Precision | Recall | F1-Score | Support |
| :--- | :--- | :--- | :--- | :--- |
| On-Time (0) | 0.16 | 0.71 | 0.26 | 70,773 |
| Delayed (1) | 0.36 | 0.04 | 0.08 | 265,859 |

**Overall Accuracy:** 18%

---

## 📂 Project Structure
```text
├── data/               # Raw and processed datasets
├── notebooks/          # Analysis and modeling Jupyter notebooks
├── images/             # Visualizations and confusion matrices
├── report.pdf          # Full academic report (LaTeX)
└── README.md
