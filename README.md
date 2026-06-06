# Stochastic Interest Rate Modelling and Prediction

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1BqllTvcjR-XiMi-B_VYDTvDei6vf-Y-w?usp=sharing)

## Overview
This project implements, calibrates, and extends the **Cox-Ingersoll-Ross (CIR) Model** to reconstruct and predict the sovereign yield curve using only the 3-month short rate as an observable input. 

The primary objective is to accurately model the term structure of interest rates and predict unobserved tenors (6-Month, 9-Month, 1-Year, and 2-Year) based on historical yield data.

## Key Features & Methodology
- **Exploratory Data Analysis:** Time-series trends, yield curve correlation matrices, and PCA decomposition to identify dominant yield curve factors (Level, Slope, and Curvature).
- **1-Factor CIR Calibration Strategies:**
  - Ordinary Least Squares (OLS) via Euler-Maruyama discretization.
  - Maximum Likelihood Estimation (MLE) using the exact non-central chi-squared transition density.
  - Cross-Sectional Optimization (XS) minimizing theoretical vs. empirical yield pricing error.
- **Dual-Factor CIR Extension:** A Longstaff-Schwartz inspired two-factor model combining a persistent and a transient factor, calibrated via Kalman Filtering.
- **Enhanced Linear Regression Model:** Direct OLS regression exploiting the inherent linearity of the CIR framework to predict yield premiums based on short-rate momentum.
- **Diagnostics & Feller Condition:** Checking mathematical boundaries for stochastic processes to prevent negative interest rates.

## Data Requirements
To run this notebook, ensure the following datasets are present in the root directory:
- `train_data.csv`
- `test_data.csv`
- `test_data_3M.csv`

## Results
The performance of the models is evaluated out-of-sample using $R^2$ scores across different tenors and a combined "Pooled $R^2$". 
- The Cross-Sectional (XS) optimized CIR Model successfully satisfied the base threshold ($R^2 > 0.85$).
- The **Enhanced CIR (Regression) Model** proved to be the best-performing model, achieving an overall pooled $R^2$ of **~0.90**.

## How to Run
1. Upload the files to a new GitHub repository.
2. Update the `YOUR_USERNAME` and `YOUR_REPO_NAME` placeholders in the "Open in Colab" link above.
3. Click the Colab badge to open the notebook.
4. Ensure the `.csv` data files are uploaded to your Colab session environment before executing the cells.
