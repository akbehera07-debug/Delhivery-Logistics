# Delhivery Logistics Data: EDA & Delivery Time Analysis

End-to-end exploratory analysis of Delhivery trip data to measure how far **actual** delivery times drift from the **estimated** (OSRM) times, and to find the routes, regions and conditions behind the gap.

**Skills:** Python (Pandas, NumPy, Seaborn) · EDA · Outlier Treatment · Feature Engineering · Statistical Analysis

## Highlights

- Cleaned **144,867 segment rows** into **26,368 route legs** and **14,817 trips** (missing hub names handled, duplicates and validity checks, implausible legs removed, ratio metric winsorised at the IQR fence).
- Engineered `delay_min`, `delay_ratio`, `severe_delay`, effective speed, time-of-day / weekday / hour, route, corridor, state, region and distance-band features.
- **Actual time is a median 2.0× the OSRM estimate** (2.21× in total hours); 98.4% of legs run longer than estimated.
- **Geography drives the gap:** East (median 2.41×) and North-East (2.52×) are worst, South best (1.82×). Short urban legs under 25 km are the least predictable (2.35×).
- **A few routes hold most of the lost time:** 21 of 267 routes (≥20 legs each) account for half of all excess hours, mainly long-haul corridors out of Gurgaon, Bhiwandi and Bangalore.
- Time of day matters a little, weekday not at all (rank-based tests with effect sizes).
- **Simple recalibration works:** scaling OSRM time by learned factors cuts mean absolute error from 107 to 47–49 min on held-out legs and lifts the share of estimates within ±25% of actual from 10% to 54–56%.

## Key charts

| Actual vs estimated time | When delays happen |
|---|---|
| ![](images/fig03_actual_vs_osrm.png) | ![](images/fig05_when_delays_happen.png) |

| Regions and states | Routes |
|---|---|
| ![](images/fig08_states.png) | ![](images/fig09_routes.png) |

## Methods

1. **Audit & cleaning:** types, timestamps, missing hub names (recovered from hub code where possible, else labelled), duplicates, validity checks.
2. **Restructuring:** cumulative columns (`actual_time`, `osrm_time`, `osrm_distance`) use the maximum within each origin→destination leg; `segment_*` columns are summed. Legs roll up to trips.
3. **Outliers:** 1.5×IQR detection; remove only physically implausible legs (41); winsorise the delay ratio for means and plots; use uncapped values for medians, rank tests and route totals.
4. **Statistics:** Shapiro-Wilk and Q-Q plots, paired t / Wilcoxon, Mann-Whitney, Kruskal-Wallis with Bonferroni pairwise tests, chi-square with Cramér's V, Spearman correlation, bootstrap confidence intervals. Effect sizes are reported alongside p-values.
5. **Route and region analysis:** median ratio and total excess hours, with minimum-volume thresholds.
6. **Hold-out check:** correction factors learned on the dataset's `training` rows and evaluated on its `test` rows.

## Recommendations

1. Replace raw OSRM time with a calibrated estimate by route type, distance band and region.
2. Model short urban legs (<25 km) separately, including dwell and congestion.
3. Focus operations work on the ~20 routes that cause half of the lost hours.
4. Plan the East and North-East with their own buffers or SLAs.
5. Capture halt/loading durations, vehicle and weather data to explain the remaining variance.

Full findings and caveats are in the notebook (section 10) and `reports/findings_and_recommendations.md`.

## Repository structure

```
delhivery-logistics-eda/
├── README.md
├── LICENSE
├── requirements.txt
├── .gitignore
├── data/
│   ├── raw/            # put delhivery_data.csv here (not committed)
│   └── processed/      # legs_clean.csv, trips_clean.csv
├── notebooks/
│   └── 01_delhivery_eda_delivery_time_analysis.ipynb
├── images/             # figures used in the notebook and README
└── reports/            # findings and summary tables (routes, states, regions)
```

## How to run

```bash
git clone https://github.com/<your-username>/delhivery-logistics-eda.git
cd delhivery-logistics-eda
pip install -r requirements.txt
# download delhivery_data.csv into data/raw/
jupyter notebook notebooks/01_delhivery_eda_delivery_time_analysis.ipynb
```

## Limitations

OSRM models free-flow driving, so part of the gap is expected. The data covers about three weeks in 2018. Route rankings use routes with at least 20 legs. Results are associations, not causal effects.
