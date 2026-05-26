# U.S. Flight Delay Analysis and Prediction (2015–2017)

An end-to-end data science and machine learning pipeline analyzing millions of commercial flight records to uncover operational bottlenecks and forecast severe arrival delays.

## Overview
This project explores the systemic causes of domestic flight delays in the United States. By combining large-scale exploratory data analysis (EDA) with advanced gradient boosting classifiers, this study demonstrates how historical scheduling and operational data can be leveraged to predict flight disruptions before an aircraft leaves the gate. 

## Project Structure
- `Airline_Delay_Analysis.ipynb`: Jupyter notebook containing the full data pipeline, from cleaning to machine learning.
- `airline_dataset.csv`: The optimized dataset containing U.S. flight records from 2015 to 2017. 
- `Report.pdf`: The final academic summary of the visualizations, statistical findings, and model evaluations.

## Key Phases
1. **Exploratory Data Analysis (EDA):** Processed millions of flight records to identify seasonal anomalies, weekly operational rhythms, and carrier/airport performance rankings. Visualized the "ripple effect" of accumulating delays throughout the day.
2. **Root Cause Analysis:** Quantified the relationships between delay triggers using correlation matrices and aggregate breakdowns, proving that internal operational bottlenecks (Late Aircraft, Carrier delays) vastly outweigh extreme weather incidents in total minutes lost.
3. **Predictive Modeling:** Developed a binary classification model to predict severe arrival delays (>= 15 minutes) using strictly pre-departure features.
    - **Optimization:** Pivoted from Random Forest to **LightGBM** to efficiently handle the massive dataset size.
    - **Class Imbalance:** Applied balanced class weights and adjusted decision thresholds to penalize the model for missing actual delays, breaking it out of the "lazy guessing" trap.

## Key Technologies
- **Python:** Primary language for data manipulation and modeling.
- **Pandas & NumPy:** Processing and engineering massive tabular datasets.
- **Scikit-Learn:** Feature engineering, train-test splitting, and performance evaluation (Classification Reports, Confusion Matrices).
- **LightGBM:** High-performance gradient boosting framework for the final predictive model.
- **Seaborn & Matplotlib:** Advanced statistical data visualization (Hexbins, Heatmaps, Bar Charts).

## Metrics & Findings
| Metric / Insight | Value / Description |
| :--- | :--- |
| **Dataset Scale** | 1.3+ Million training rows |
| **Primary Delay Driver** | Late Inbound Aircraft / Carrier Inefficiency |
| **Most Reliable Time** | Autumn Months (Sept-Nov) / Early Morning (6AM-8AM) |
| **Model Recall (Class 1)** | 0.63 (Successfully caught 63% of true severe delays) |

## Author
**Sepehr Barekati**
