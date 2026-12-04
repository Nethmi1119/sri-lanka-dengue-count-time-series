# sri-lanka-dengue-count-time-series
Count time series theory and an R-based application to monthly dengue forecasting in Sri Lanka.

# Count Time Series Models

**An Application to Monthly Dengue Cases in Selected Reporting Areas of Sri Lanka (2010–2020)**

Group seminar project for **Advanced Topics in Time Series**, completed during the second semester of our third year at the University of Kelaniya.

## Project overview

- 📘 **Theory:** We first explained Poisson INGARCH, Negative Binomial INGARCH, seasonal INGARCH, and INAR(1).
- 🎯 **Real-world application:** We then asked how well past monthly dengue counts could predict future reported cases, and whether fitted models could improve on simple forecasts.
- 📊 **Analysis in R:** We explored monthly dengue data from 26 reporting areas and compared five count time series models in Colombo, Trincomalee, and Mullaitivu, representing high, medium, and low reported case counts.

## Results

- Negative Binomial INGARCH represented the variability in reported counts better than Poisson INGARCH and was selected as a common model structure for the three areas.
- In the 2019–2020 test period, simple benchmarks achieved the lowest RMSE in all three areas. Negative Binomial INGARCH achieved the lowest MAE in Trincomalee.

## My contribution

I carried out the analysis in R, including data cleaning, exploratory analysis, area selection, model fitting, diagnostics, forecasting, and evaluation.

## Run the analysis

1. Download the dataset from the link below and place it at the path used in the first R Markdown file.
2. Run the data preparation and EDA file first to produce `Cleaned_Dengue_Data.csv`.
3. Run the area selection, model fitting, and forecasting files in order.

## Dataset

[Sri Lanka Dengue Cases 2010–2020 — Kaggle](https://www.kaggle.com/datasets/sadaruwan/sri-lanka-dengue-cases-2010-2020)
