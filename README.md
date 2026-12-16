# ERCOT Regional Electricity Demand Forecasting

A collaborative data science project focused on forecasting hourly electricity demand in the Electric Reliability Council of Texas (ERCOT) region.

## Project Overview

This project explores how historical electricity-demand patterns can be used to forecast future hourly demand. The team prepared and analyzed hourly energy data, developed and evaluated forecasting models, and compared model performance with ERCOT's published day-ahead forecast.

The work followed a time-series forecasting workflow that included data preparation, exploratory analysis, model development, rolling forecasts, and evaluation.

## My Contribution

I served as a **data scientist** on this project, focusing on forecasting model development and exporting hourly predictions for evaluation and comparison. The project was completed collaboratively, and the notebooks reflect the broader team's work.

## Methods and Analysis

Project work included:

- Preparing hourly electricity-demand data for time-series modeling
- Exploring demand patterns and forecasting behavior
- Developing and evaluating multiple forecasting models, including rolling SARIMA and weather-informed machine-learning approaches
- Using a rolling-forecast process to evaluate predictions over time
- Comparing model results with ERCOT's day-ahead forecast benchmark
- Exploring a 50/50 hybrid forecast combining Rolling SARIMA and Weather XGBoost
- Visualizing and interpreting model performance

On the 8,640 hours shared by all forecast series, the fixed 50/50 hybrid had a lower mean absolute error than the individual project-developed model series. ERCOT's published day-ahead forecast remained the strongest benchmark on that same comparison period. See the notebooks for the full metrics, methodology, and important evaluation limitations.

## Repository Contents

| File | Description |
|---|---|
| `forecasting_electricy_demand_model_building.ipynb` | Forecasting model development and evaluation |
| `DSC450_ERCOT_Visualization_FULLnotebook.ipynb` | Project visualizations, model comparisons, diagnostics, and hybrid analysis |
| `eia930_erco_cleaned.csv` | Prepared hourly electricity-demand dataset |
| `ercot_model_predictions_comparison_with_hybrid.csv` | Hourly actual demand and model predictions, including the fixed 50/50 hybrid series |

The visualization notebook automatically looks for the prediction CSV by its `ercot_model_predictions_comparison` filename prefix. Keep both CSV files in the same folder as the notebook when running it.

## Tools

- Python
- Pandas and NumPy
- Statsmodels
- Scikit-learn
- Matplotlib and Seaborn
- Jupyter Notebook

## Project Context

This repository is a portfolio copy of collaborative university coursework. The original team repository remains unchanged. The contribution described above identifies my individual role within the larger project.
