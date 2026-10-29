# Housing Price Forecasting Project

Big Tech Compensation and Housing Prices: Is Seattle Different from Other U.S. technology hub Cities? 

---

## Project Overview


- **Objective:** To investigate whether the relationship between technology-sector wages and housing price growth is stronger in Seattle than in other major U.S. technology hubs, and to evaluate whether historical wage indicators improve housing price forecasts. 
- **Domain:** Housing Economics, Labor Market Analytics, and Forecasting
- **Study Areas**: Seattle, San Jose, New York, Austin, and Dallas metropolitan areas
- **Key Techniques:** Exploratory Data Analysis (EDA), Feature Engineering, Panel Regression, City and Time Fixed Effects, Interaction Terms, Time-Series Forecasting, Ridge Regression, and Rolling Backtesting

---

## Project Structure

```
├── data/                 # Raw and processed data
├── code/                 # Jupyter notebooks and Python scripts
├── reports/              # Generated reports and visualizations
├── requirements.txt      # Dependencies
└── README.md             # Project documentation
```

---

## Data

1. Zillow Home Value Index (ZHVI)

Source: https://www.zillow.com/research/data/

Description: Monthly estimates of typical home values across U.S. housing markets. We plan to use metropolitan-area ZHVI data for one-, two-, and three-bedroom homes to compare historical housing price trends and construct forecasting targets.

2. OFLC Disclosure Data

Source: https://www.dol.gov/agencies/eta/foreign-labor/performance

Description: Employer-reported wage information from Labor Condition Application (LCA) disclosure records, including application dates, occupations, worksite locations, and wage information. We plan to filter relevant technology occupations and aggregate reported wages by metropolitan area and month.

---

## Analysis

Our analysis will follow a comparative longitudinal approach with an additional forecasting component.

1. Data Cleaning and Integration

We will clean the Zillow and OFLC datasets, standardize geographic identifiers, and align observations by metropolitan area and month.

For OFLC data, we will standardize wage units, filter technology-related occupations, and aggregate case-level records into monthly median reported wages and application counts.

We will examine missing values, monthly sample sizes, and the consistency of reported wages before merging the datasets.

2. Exploratory Data Analysis (EDA)

We will visualize historical housing prices and technology-sector wage trends across the five metropolitan areas.

We will compare annual growth rates, examine correlations, and investigate whether historical wage changes precede housing price movements.

3. Feature Engineering

We will construct predictive variables, including:
Monthly and year-over-year housing price growth
Year-over-year technology wage growth
Lagged housing price growth
Lagged technology wage growth
Rolling averages of wage indicators
Metropolitan area identifiers
For the forecasting component, the primary target will be housing price growth over the next 12 months.

4. Panel Regression Modeling

We will develop three regression specifications:
Model 0 — Baseline Fixed Effects: Housing price growth explained by metropolitan area and time fixed effects.
Model 1 — Wage-Augmented Fixed Effects: Adds lagged technology wage growth to evaluate its association with housing price growth.
Model 2 — Seattle Interaction Model: Includes an interaction between the Seattle indicator and lagged wage growth to investigate whether Seattle's estimated relationship differs from the other metropolitan areas.
These models will be used to examine historical associations rather than establish causality.

5. Housing Price Forecasting

We will compare three forecasting approaches:
Naive Baseline: Predicts future housing price growth using recent historical growth.
Housing-Only Model: Uses historical housing price indicators to forecast future growth.
Wage-Augmented Model: Adds historical technology-sector wage indicators to evaluate their incremental predictive value.
We plan to use regularized regression models, including Ridge Regression, depending on the available data.

6. Model Evaluation

We will evaluate forecasting performance using chronological training and testing periods and rolling-origin backtesting.
Our primary evaluation metrics will include:
Mean Absolute Error (MAE)
Root Mean Squared Error (RMSE)
Directional Accuracy
Relative Forecast Improvement
We will compare performance across metropolitan areas, with particular attention to Seattle.

To reproduce the results, the code should be run in the following order: first, load and clean the Zillow and OFLC datasets; second, aggregate OFLC records and merge them with Zillow monthly observations; third, perform EDA and feature engineering; fourth, estimate panel regression models; fifth, develop forecasting models; and finally, conduct backtesting, compare performance, and generate visualizations.

---

## Results

Analysis in progress.

The final results will include:

Comparisons of housing price and technology wage trends across five metropolitan areas

Estimated relationships between lagged wage growth and housing price growth

Seattle-specific regression interaction results

Forecasting performance comparisons between housing-only and wage-augmented models

Evaluation of whether technology-sector wage indicators improve housing price forecasting accuracy

Results will be updated after data processing, modeling, and validation are completed.

---

## Authors

- Jisoo Ahn - [@jisoo-ahn](https://github.com/jisoo-ahn)
- Alex Robinson -
- Linh Chung - 

---

## Acknowledgements

- Tools/Libraries Used: Python, pandas, NumPy, Matplotlib, Seaborn, SciPy, statsmodels, and scikit-learn
- Data Sources: Zillow Research and the U.S. Department of Labor, Office of Foreign Labor Certification (OFLC)
- Course Materials: DATA 5100, Fall Quarter 2026, Seattle University
- Additional References: U.S. Bureau of Labor Statistics, CBRE Scoring Tech Talent, and relevant research on technology employment and housing markets