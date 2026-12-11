# Big Tech Compensation and Housing Prices

**Is Seattle Different from Other U.S. Technology Hub Cities?**

This project examines whether wage growth reported by selected technology employers is associated with annual housing-value growth and improves one-year-ahead housing forecasts across 14 U.S. city-level markets, with a descriptive comparison for Seattle. Understanding whether wage information adds predictive value beyond historical housing trends can help clarify the usefulness and limitations of labor-market indicators in housing forecasting.

## Project Overview

The study combines employer-reported wages from U.S. Department of Labor disclosure records with the city-level Zillow Home Value Index (ZHVI). The final analysis uses annual data because monthly wage coverage varies substantially over time. The matched panel contains 238 city-year observations from 2009–2025, with 224 consecutive-year growth observations.

- **Domain:** Housing Economics / Labor Market Analytics / Forecasting
- **Methods:** Data cleaning, geographic harmonization, annual aggregation, coverage sensitivity analysis, exploratory data analysis, lagged correlations, pooled ordinary least squares (OLS), Cook’s distance, residual diagnostics, Ridge regression, and expanding-window backtesting.
- **Main finding:** The selected wage measure does not establish a reliable pooled linear association with housing growth or improve one-year-ahead forecasts in the evaluated models.
- **Presentation:** [Housing Forecast Presentation (PDF)](Housing_Forecast_Presentation.pdf)

## Repository Structure

The repository uses capitalized `Code/` and `Data/` directories.

| File or directory | Description |
|---|---|
| [Code/Updated Cleaning Process(2).ipynb](Code/Updated%20Cleaning%20Process%282%29.ipynb) | Updated wage preparation, deduplication, coverage analysis, and cleaning audits. |
| [Code/2.wage_Sensitivity_Analysis.ipynb](Code/2.wage_Sensitivity_Analysis.ipynb) | Wage coverage sensitivity and annual wage construction. |
| [Code/3.housing_Sensitivity_Analysis.ipynb](Code/3.housing_Sensitivity_Analysis.ipynb) | Housing aggregation sensitivity and annual housing construction. |
| [Code/4.EDA_w_yearly_data.ipynb](Code/4.EDA_w_yearly_data.ipynb) | Annual data merging, growth calculations, and correlation analysis. |
| [Code/5.Modeling.ipynb](Code/5.Modeling.ipynb) | OLS, influence diagnostics, residual analysis, and forecasting. |
| [Code/Cleaned Wage Dataset.ipynb](Code/Cleaned%20Wage%20Dataset.ipynb) and [Code/Cleaned Wage Dataset 2.ipynb](Code/Cleaned%20Wage%20Dataset%202.ipynb) | Earlier wage preparation notebooks retained for reference. |
| [Code/EDA.ipynb](Code/EDA.ipynb) | Earlier exploratory analysis retained for reference. |
| [Data/incode_data/target_city_list.csv](Data/incode_data/target_city_list.csv) | Target-city lookup table. |
| [Data/wage data/](Data/wage%20data/) | Employer wage extracts, monthly summaries, raw-data sample, and audit files. |
| [Data/housing data/](Data/housing%20data/) | City-level Zillow housing-value data. |
| [Data/incode_data/](Data/incode_data/) | Intermediate annual datasets, merged panel, city lookup, and backtest predictions. |
| [Housing_Forecast_Presentation.pdf](Housing_Forecast_Presentation.pdf) | Group presentation slide deck. |
| `requirements.txt` | Python dependencies for environment setup. |
| [LICENSE](LICENSE) | MIT license for the project code. |
| `README.md` | Project documentation and reproduction instructions. |

## Data and Access

### Original sources

- [U.S. Department of Labor OFLC disclosure data](https://www.dol.gov/agencies/eta/foreign-labor/performance): employer-reported wage and application disclosure records.
  - [Download the raw wage data (ZIP)](https://drive.google.com/file/d/18adgYJw92IpoVGhxdxK_S2nE3VKDCqWP/view?usp=sharing). The archive contains the 17 original OFLC disclosure files used in this analysis (FY2009–FY2025).
- [Zillow Research housing data](https://www.zillow.com/research/data/): city-level Zillow Home Value Index.

The repository includes processed wage extracts for 2009–2025, monthly summaries, audit files, and housing data. The raw wage folder contains the FY2009 spreadsheet. The ZIP archive linked above contains the full set used for wage cleaning. Consult the original providers’ usage and redistribution terms before redistributing third-party data.

### Included analysis-ready files

| File | Description |
|---|---|
| [annual_wage.csv](Data/incode_data/annual_wage.csv) | Annual wage summaries. |
| [annual_housing.csv](Data/incode_data/annual_housing.csv) | Annual housing-value summaries. |
| [merged.csv](Data/incode_data/merged.csv) | Matched annual wage and housing panel used in modeling. |
| [backtest_predictions.csv](Data/incode_data/backtest_predictions.csv) | Saved out-of-sample forecast predictions. |
| [target_city_list.csv](Data/incode_data/target_city_list.csv) | Target-city lookup table. |
| [H1B_Monthly_All_Observed.csv](Data/wage%20data/H1B_Monthly_All_Observed.csv) | Observed monthly wage summaries used in the annual workflow. |
| [City-level ZHVI CSV](Data/housing%20data/City_zhvi_uc_sfrcondo_tier_0.33_0.67_sm_sa_month.csv) | Monthly housing-value series. |

### Data definitions and coverage

- **Wage measure:** Certified application records associated with Apple, Microsoft, Alphabet/Google, Amazon, Meta/Facebook, NVIDIA, AMD, Micron, and Tesla. Reported wages are converted to monthly equivalents. Annual wages are the median of available monthly median wages, rather than the median of all applications within the year.
- **Housing measure:** City-level, smoothed and seasonally adjusted ZHVI for single-family residences and condominiums. Annual housing values are the median of monthly values.
- **Period and sample:** 2009–2025; 14 geographic units; 238 matched city-years. Reston and Herndon are combined into one unit.

| State | Geographic units |
|---|---|
| California | Cupertino, Mountain View, Palo Alto, Santa Clara, Sunnyvale |
| New York | New York |
| Texas | Austin, Irving |
| Virginia | Reston–Herndon |
| Washington | Bellevue, Issaquah, Kirkland, Redmond, Seattle |

A balanced annual panel does not imply complete monthly coverage. Median annual wage coverage is four months in each year from 2020–2025, and some retained city-years contain only one observed month. The annual wage workflow uses all observed monthly summaries, rather than restricting every month to at least five applications.

Application wages are a selected administrative proxy, not realized earnings or total compensation for the entire local workforce. Values are nominal.

## Analysis

1. **Data preparation:** Standardize wage units and geographic identifiers, check duplicates and coverage, and construct the Reston–Herndon composite.
2. **Aggregation sensitivity:** Compare June–September summaries with twelve-month summaries to assess how incomplete monthly coverage affects annual levels and growth.
3. **Annual integration and EDA:** Merge annual wages and housing values by city, state, and year. Calculate consecutive-year growth and compare contemporaneous, one-year-lagged, and two-year-lagged wage–housing correlations.
4. **Association analysis:** Estimate pooled OLS, inspect influential observations using Cook’s distance, and compare results after excluding selected influential cases. Examine residual serial dependence using city-specific Ljung–Box tests with Holm adjustment.
5. **Forecasting:** Compare a persistence baseline, housing-only Ridge, and wage-augmented Ridge using expanding training windows. Standardization and city encoding are fitted within each training fold. The Ridge penalty is fixed at 10.
6. **Evaluation:** Compare MAE and RMSE across 70 held-out city-years, covering outcome years 2021–2025, and examine Seattle separately.

For OLS, annual growth is an arithmetic percentage change:

$$
g_{V,i,t}=100\left(\frac{V_{i,t}}{V_{i,t-1}}-1\right).
$$

The association model is:

$$
g_{H,i,t}=\alpha+\beta g_{W,i,t}+\varepsilon_{i,t}.
$$

Forecasting instead uses 100-times-log growth. Housing-only Ridge uses current housing growth, housing growth lagged one and three years, and city indicators. The augmented model adds wage growth lagged one year to predict the next year’s housing growth.

The completed association analysis does not include city/year fixed effects or a Seattle interaction term. Seattle comparisons therefore describe forecast performance rather than formally establish a distinct wage–housing relationship.

## Results

The analysis does not establish a reliable pooled linear relationship between the selected wage-growth measure and annual housing growth. The full-sample OLS wage coefficient is **0.0443**, with a **95% confidence interval of −0.1352 to 0.2238**, **p = 0.6271**, and **$R^2 = 0.001$**. The reported inference uses conventional OLS standard errors.

On the common sample of 196 city-years, correlations are **0.046** contemporaneously, **−0.036** at a one-year wage lag, and **0.013** at a two-year lag. Excluding influential observations does not produce a coefficient whose confidence interval excludes zero.

Coverage sensitivity is substantially greater for wages than housing: the mean absolute difference between four-month and twelve-month growth estimates is **3.93 percentage points for wages** and **0.70 percentage points for housing**, evaluated on their respective sensitivity samples.

| Forecast model | MAE | RMSE |
|---|---:|---:|
| Persistence baseline | 10.370 | 12.852 |
| Housing-only Ridge | **8.958** | **10.871** |
| Housing + wages Ridge | 9.272 | 11.216 |

Errors are in points of 100-times-log housing growth; lower is better. All models use the same 70 held-out observations.

Adding wages increases pooled MAE by **3.50%**. In Seattle, MAE rises from **7.216** to **7.454**, a **3.30%** increase. These are descriptive performance differences; no formal forecast-comparison test or confidence interval was estimated.

## Conclusion and Limitations

Housing-only Ridge produced the lowest MAE and RMSE in the evaluated backtest. Adding the selected lagged wage measure did not improve forecasts overall or in Seattle. The findings apply to this wage proxy, model specification, and five-year evaluation window. They do not show that technology employment or compensation has no economic effect on housing. The backtest is retrospective and assumes origin-year data are available before forecasting. The descriptive Seattle comparison does not establish that Seattle has a statistically distinct wage–housing relationship.

## Installation and Reproduction

### 1. Set up the environment

```bash
git clone https://github.com/jisoo-ahn/Housing-Data-Analysis.git
cd Housing-Data-Analysis
python -m venv .venv
source .venv/bin/activate  # macOS/Linux
# On Windows PowerShell: .venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
jupyter notebook
```

The dependency list includes pandas, NumPy, Matplotlib, Seaborn, SciPy, statsmodels, scikit-learn, MLForecast, utilsforecast, Excel readers, and Jupyter. Versions are not pinned; the environment has not been independently validated from a fresh clone.

### 2. Run the final annual workflow

The repository contains the intermediate CSV files, so readers can start with the annual EDA or modeling notebooks without rebuilding the entire raw-data pipeline.

| Step | Notebook | Input or output |
|---|---|---|
| 1 | [Wage sensitivity analysis](Code/2.wage_Sensitivity_Analysis.ipynb) | Monthly wage inputs → `annual_wage.csv` |
| 2 | [Housing sensitivity analysis](Code/3.housing_Sensitivity_Analysis.ipynb) | Monthly housing inputs → `annual_housing.csv` |
| 3 | [Annual EDA](Code/4.EDA_w_yearly_data.ipynb) | Annual wage and housing files → `merged.csv` |
| 4 | [Annual modeling](Code/5.Modeling.ipynb) | `merged.csv` → OLS diagnostics, forecasting, `backtest_predictions.csv` |

To rebuild the wage inputs, run the [wage cleaning notebook](Code/Updated%20Cleaning%20Process%282%29.ipynb) with the original OFLC disclosure files and the [target-city lookup table](Data/incode_data/target_city_list.csv). Set the notebook’s input paths to those files before running it.

### 3. Configure data paths

Some notebooks still use machine-specific absolute paths or expect input CSVs in the notebook working directory. Update input and output paths to match the cloned repository before running. For example, when the working directory is `Code/`, use:

```python
from pathlib import Path
import pandas as pd

# Locate the included analysis-ready datasets.
DATA_DIR = Path('../Data/incode_data')
df = pd.read_csv(DATA_DIR / 'merged.csv', parse_dates=['YEAR'])
```

For annual EDA, point the input paths to `Data/incode_data/annual_housing.csv` and `Data/incode_data/annual_wage.csv`. For wage cleaning and sensitivity analysis, adjust paths to `Data/wage data/`; for housing sensitivity, use `Data/housing data/`. If regenerating intermediate outputs, direct them to `Data/incode_data/` or update the downstream input paths accordingly.

Restart the kernel and run each selected notebook from top to bottom. A fully automated end-to-end run from a fresh clone has not yet been verified.

## Presentation

The group presentation is available as [Housing_Forecast_Presentation.pdf](Housing_Forecast_Presentation.pdf).

## Authors

- Jisoo Ahn — [@jisoo-ahn](https://github.com/jisoo-ahn)
- Alex Robinson
- Linh Chung

## References and Acknowledgements

- U.S. Department of Labor, Office of Foreign Labor Certification. [Performance Data](https://www.dol.gov/agencies/eta/foreign-labor/performance).
- Zillow Research. [Housing Data](https://www.zillow.com/research/data/).
- Moretti (2010), [*Local Labor Markets*](https://www.iza.org/en/publications/dp/4905/local-labor-markets).
- Saiz (2010), [*The Geographic Determinants of Housing Supply*](https://doi.org/10.1162/qjec.2010.125.3.1253).
- Seattle University, DATA 5100, Fall Quarter 2026.
- Python and the open-source scientific computing community.

## License

Project code is licensed under the MIT License; see [LICENSE](LICENSE). Third-party datasets remain subject to their respective providers’ terms.
