# Salmon Survival Machine Learning Analysis

This repository contains the Jupyter notebooks from my final-year dissertation project on salmon survival prediction and potential tipping-point behaviour in Snake/Columbia River spring–summer Chinook salmon.

The project investigates whether annual smolt-to-adult return rate (SAR) data, combined with environmental, ocean, timing, and policy-related features, can support useful prediction or evidence of threshold-like changes in salmon survival.

## Repository Contents

This repository contains six notebooks:

1. **FYP Utilities**  
   Shared helper code used across the project, including functions for data handling, feature preparation, validation, metrics, plotting, and model evaluation.

2. **FYP EDA**  
   Exploratory data analysis of the salmon SAR dataset and associated predictor variables. This includes inspection of trends, missing values, feature groups, and relationships between survival and environmental variables.

3. **FYP Predictions**  
   Predictive modelling experiments using different feature groups and validation approaches. The notebook compares model performance and evaluates how well annual SAR can be predicted from the available data.

4. **FYP Residuals**  
   Residual analysis of model predictions, used to inspect where models performed poorly and whether errors showed meaningful structure over time.

5. **FYP Thresholds**  
   Analysis of potential threshold or tipping-point behaviour in salmon survival, including attempts to identify whether sharp changes or non-linear regime shifts were supported by the data.

6. **FYP Regimes**  
   Investigation of survival patterns across possible environmental or ocean regime periods, including comparison of model behaviour under different conditions.

## Project Aim

The original aim was to explore whether machine learning could identify and characterise turning points in salmon survival. As the project developed, the focus became more cautious: testing whether the available annual SAR data was strong enough to support predictive modelling or tipping-point claims.

The final conclusion was that the dataset could support exploratory modelling and comparison of feature groups, but did not provide enough evidence for a strong tipping-point claim. The work therefore emphasises careful validation, uncertainty, and avoiding overclaiming from a small annual dataset.

## Methods Used

The project includes:

- exploratory data analysis
- feature grouping and feature engineering
- time-aware validation
- regression modelling
- benchmark comparisons
- residual analysis
- threshold analysis
- regime-based analysis
- model performance comparison

## Main Tools

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn

## Notes

These notebooks are uploaded to show the structure, analysis, modelling process, and reasoning behind the dissertation project.

They are not intended to be run directly from this repository, because the raw data files and local project environment are not included. The notebooks are provided as a record of the completed analytical work.
