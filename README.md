# Bike Sharing Analysis

Exploratory data analysis and business intelligence dashboard on Capital Bikeshare daily rental data, covering usage patterns by time, user type, season, and weather.

## Project Overview

This project analyzes daily bike-sharing rental data to understand how time, user type, seasonality, and weather conditions affect rental demand. The analysis was built in two parts: a Python-based exploratory data analysis in Jupyter Notebook, and a Power BI dashboard that presents the resulting KPIs and trends for a business audience.

**Objective:** Identify usage patterns and demand drivers in a bike-sharing system to support operational and marketing decisions (fleet distribution, maintenance timing, promotions).

**Business problem:** Bike-sharing operators need to understand *when* and *under what conditions* demand rises or falls, so that bike availability, maintenance schedules, and marketing campaigns can be planned around real usage patterns rather than guesswork.

**Output:** A Jupyter Notebook with exploratory analysis and visualizations, plus a Power BI dashboard summarizing rental KPIs, seasonal and weather trends, and user segmentation.

## Dataset

- **Name:** Bike Sharing Dataset (daily aggregation — `day.csv`)
- **Source:** [Kaggle — `yasserh/bike-sharing-dataset`](https://www.kaggle.com/datasets/yasserh/bike-sharing-dataset), retrieved via the `kagglehub` library
- **Records:** 730–731 rows (one row per day; see note below)
- **Variables (16 columns):** `instant`, `dteday`, `season`, `yr`, `mnth`, `holiday`, `weekday`, `workingday`, `weathersit`, `temp`, `atemp`, `hum`, `windspeed`, `casual`, `registered`, `cnt`
- **Key metrics:** `cnt` (total daily rentals), `casual` and `registered` (rentals by user type)
- **Dimensions:** season, year, month, weekday, holiday/working-day flag, weather situation

**⚠️ Data period note:** The raw `dteday` column contains dates labeled 2018–2019, and the Power BI dashboard title reflects this ("Capital Bike Sharing, 2018–2019"). However, the notebook's own year-over-year analysis maps the `yr` field (0/1) to 2011 and 2012, following the original Capital Bikeshare/UCI dataset convention. This is an inconsistency in the underlying Kaggle source file, not something introduced by this analysis. Anyone reusing this project should confirm and standardize the actual reporting period before treating the labeled years as ground truth.

## Business Questions

This analysis was guided by the following questions (as originally scoped in the notebook):

1. How have casual and registered user rentals grown year over year?
2. What are the rental patterns by month and time of day?
3. How do rentals differ between working days, weekends, and holidays?
4. How do rentals differ across seasons?
5. How does weather condition relate to rental volume?
6. Which environmental factors correlate with rental volume?

> Note: the dataset used (`day.csv`) is aggregated at the daily level, so "time of day" patterns in Question 2 could not be analyzed — only monthly patterns are covered in the actual analysis.

## Analysis Workflow

```
Raw Dataset (Kaggle, via kagglehub)
   → Data Assessment (structure, missing values, duplicates, descriptive stats)
   → Data Cleaning (dteday type conversion)
   → Exploratory Data Analysis (correlation, distribution, scatter plots)
   → Business Question Analysis (groupby aggregations by year, month, day type, season, weather)
   → Visualization (matplotlib/seaborn)
   → Power BI Dashboard (KPI cards, trend charts, segmentation)
   → Business Insights & Recommendations
```

## Data Cleaning & Preparation

- Checked dataset structure and data types (`.info()`)
- Verified missing values: **0 missing values** across all 16 columns
- Verified duplicate rows: **0 duplicates**
- Converted `dteday` from string to `datetime64` format
- No imputation, outlier removal, or feature engineering beyond readable label mapping (e.g., mapping numeric season/weather/day codes to descriptive names, and deriving a `day_type` column for Working Day / Weekend / Holiday)

Because the source data had no missing values or duplicates, cleaning here was limited to type correction and label mapping rather than extensive remediation.

## Exploratory Data Analysis

**Correlation Analysis**
- Full Pearson correlation heatmap across all numeric variables
- `temp` and `atemp`: r = 0.99 (near-duplicate variables)
- `registered` and `cnt`: r = 0.95 (registered users dominate total volume)
- `temp`/`atemp` and `cnt`: r ≈ 0.63 (positive)
- `windspeed` and `cnt`: r ≈ -0.24 (negative)
- `hum` and `cnt`: r ≈ -0.10 (weak negative)

**Distribution Analysis**
- Histograms with KDE for `cnt`, `casual`, `registered`, `temp`, `hum`, `windspeed`
- `cnt` and `registered` are roughly symmetric; `casual` is right-skewed
- `temp` shows a bimodal distribution reflecting distinct cold/warm season clusters

**Time Analysis**
- Year-over-year growth in rentals for both user types
- Monthly rental trend across the full year

**User Analysis**
- Casual vs. registered rental volume and growth comparison

**Seasonal Analysis**
- Average and total rentals by season

**Weather Analysis**
- Average rentals by weather condition (Clear/Partly Cloudy, Mist/Cloudy, Light Rain/Snow)

**Working Day Analysis**
- Average and total rentals by Working Day / Weekend / Holiday

All statistical relationships reported are **correlation coefficients only** — no formal hypothesis testing (e.g., t-tests, p-values) or predictive modeling was performed.

## Power BI Dashboard

The dashboard consolidates the notebook's findings into a business-facing view:

- **KPI Cards:** Total Rides, Average Rides/Day, Registered Share, Casual Share, Working Day Uplift
- **User Segmentation:** Donut chart of registered vs. casual rental share
- **Seasonal Trends:** Bar chart of total rides by season, plus a season-level breakdown table (casual, registered, total, % of total)
- **Weekly Pattern:** Average rides per day by weekday (Sunday–Saturday)
- **Weather Impact:** Average rides per day by weather condition
- **Year-over-Year Trend:** Monthly rental volume, 2018 vs. 2019

Some dashboard views — the per-weekday breakdown, the year-split monthly trend, and the season-level casual/registered table — extend beyond what was explicitly computed in the notebook, but are directionally consistent with the notebook's findings and were built from the same underlying dataset.

*(Add dashboard screenshot here once exported as an image file: `![Bike Sharing Dashboard](images/bike-sharing-dashboard.png)`)*

## Key Findings

1. **Registered users dominate the platform.** They account for ~81% of total rides (2.67M of 3.29M), with casual users making up the remaining ~19% (620K rides).
2. **Strong year-over-year growth.** Registered rentals grew ~68% and casual rentals grew ~51% between the two years covered in the data; combined ride volume grew roughly 65%.
3. **Fall is the peak season.** Fall recorded the highest total volume (1,061,129 rides) and the highest daily average (~5,644 rides/day), followed by Summer (918,589 total / ~4,992 avg).
4. **Spring is consistently the weakest season**, with less than half the total volume of Fall (469,514 rides, ~2,608 avg/day).
5. **Working days slightly outperform weekends and holidays.** Average daily rentals: Working Day ~4,590, Weekend ~4,390, Holiday ~3,735 — consistent with commuter-driven usage.
6. **Weather strongly affects demand.** Average daily rentals drop from ~4,877 (clear weather) to ~4,045 (mist/cloudy, -17%) to ~1,803 (light rain/snow, -63%).
7. **Temperature is the strongest environmental driver of demand** (r ≈ 0.63), while windspeed has a moderate negative relationship (r ≈ -0.24) and humidity has only a weak negative relationship (r ≈ -0.10).
8. **Monthly demand is highly seasonal**, peaking in August (~350K rides) and bottoming out in January (~135K rides).

## Business Recommendations

*The following are recommendations derived from the findings above — they represent suggested actions, not implemented business changes.*

- Align bike fleet availability with seasonal demand, prioritizing readiness ahead of Fall and Summer.
- Schedule preventive maintenance and redistribute bikes ahead of peak-season periods.
- Prioritize operational readiness on working days to serve registered/commuter demand.
- Explore conversion strategies (e.g., subscription offers) to move casual users into the registered segment.
- Adjust operational planning around weather forecasts, since rain/snow sharply reduces demand.
- Time promotional campaigns for lower-demand periods (e.g., Spring, early winter months) to smooth demand.
- Extend the analysis with location, user demographics, and time-of-day data (would require an hourly dataset) for more granular targeting.

## Tools & Technologies

| Category | Tools |
|---|---|
| Programming Language | Python |
| Data Handling | Pandas, NumPy |
| Data Acquisition | kagglehub |
| Visualization | Matplotlib, Seaborn |
| Business Intelligence | Power BI |
| Environment | Jupyter Notebook |

## Project Structure

Current repository contents:

```text
Bike_Sharing_Analysis/
│
├── README.md
├── Bike_Sharing_Analysis_Revised.ipynb
└── bike_sharing_cleaned.csv
```

**Recommended (not yet present):**
```text
├── images/              # dashboard screenshots, exported charts
├── dashboard/            # .pbix file
└── requirements.txt      # Python dependencies
```

## Conclusion

This project demonstrates a complete exploratory data analysis workflow — from data assessment and cleaning through correlation analysis, business-question-driven aggregation, and visualization — translated into a business-facing Power BI dashboard. The analysis identifies clear seasonal, weather-driven, and user-type patterns in bike-sharing demand that could inform fleet and marketing decisions.

## Future Improvements

*The following are potential extensions, not part of the current project:*

- SQL-based analysis for larger or relational datasets
- Statistical hypothesis testing to validate observed differences
- Demand forecasting / time-series modeling
- Predictive modeling for rental volume
- Automated data pipeline for recurring updates
- More advanced Power BI data modeling (e.g., star schema, DAX measures) and Power Query transformations
- Hourly-level analysis (requires the hour-level Capital Bikeshare dataset) to address the original "time of day" business question
