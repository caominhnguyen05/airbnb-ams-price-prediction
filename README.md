# Airbnb Amsterdam Price Prediction & Market Analysis

## Project Overview

In this project, my goal is to develop a machine learning model capable of predicting the nightly price of Airbnb listings in Amsterdam. By analyzing various features, ranging from physical property characteristics to host reputation, we aim to understand the primary drivers of nightly rental price and provide accurate price estimates.

The goal is not only accurate prediction, but extracting actionable marketplace insights:

- What drives listing prices?

- How important is location?

- Do host characteristics affect pricing?

- Can we estimate a fair market price?

Such models can be used by a travel platform to recommend competitive prices, detect overpriced listings, and improve marketplace liquidity.

## Dataset

Source: [Inside Airbnb](https://insideairbnb.com/get-the-data/)

- Dataset: Amsterdam, Netherlands
- Snapshot Date: September 2025
- Context: The dataset contains detailed information about short-term rental listings located in Amsterdam as of late 2025. It includes information on nearly 80 attributes per listing, including property characteristics, geographical coordinates, host information, pricing, and availability.

## Data Cleaning & Feature Engineering

Key preprocessing steps:

- Removed extreme outliers (1st–99th percentile prices)

- Converted price to numeric and log-transformed target variable

- Handled missing values

- Encoded categorical variables (room type, neighborhood)

**Target variable:**

log(price) — reduces skewness and stabilizes variance

## Exploratory Data Analysis

### Room types

Entire homes/apartments dominate the market (~78%), followed by private rooms (~21%).
Entire homes are significantly more expensive and show wider price variability.

### Location matters

Listings near the historic city centre, around the "Canal Ring" have noticeably higher prices.

### Key Pricing Drivers

Strong positive influence:

- Accomodates / beds
- Location
- Bathrooms
- Review Activity

Moderate influence:

- Host superhost status
- Availability

Weak influence:

- Minimum/Maximum nights
- Total listings count
- Host response rate

## Model

Model used: Random Forest Regressor
Why Random Forest:

- Handles nonlinear pricing behavior

- Robust to noisy marketplace data

- Works well with mixed feature types

- Provides interpretable feature importance

Hyperparameter tuning performed using validation set grid search.

## Model Performance

| Metric | Value |
| ------ | ----- |
| MAE    | €57.6 |
| R^2    | 0.67  |
| MAPE   | 23.4% |

Interpretation:

On average, predicted prices differ from actual listing prices by approximately €57.6, or about 23%.
Given the human-driven nature of pricing decisions, this indicates strong predictive capability.

## Key Insights

- Location is the strongest pricing factor

- Property size matters more than reviews

- Many listings appear overpriced relative to market patterns

## How to Run

```python
git clone https://github.com/caominhnguyen05/airbnb-ams-price-prediction.git
cd airbnb-ams-price-prediction

pip install -r requirements.txt
```

Open notebooks in order:

1. 01_data_cleaning.ipynb

2. 02_eda_model_training.ipynb

## Business Application

A pricing recommendation system based on this model could:

- Suggest optimal nightly rental price to hosts
- Detect underpriced listings (increase host revenues)
- Detect overpriced listings (increase bookings)
- Improve marketplace efficiency

## Author

Cao Minh Nguyen

Computer Science student
