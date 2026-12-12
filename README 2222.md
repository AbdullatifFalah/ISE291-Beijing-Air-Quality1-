# Estimating PM2.5 Concentrations Across Beijing Monitoring Stations

**ISE-291: Introduction to Data Science — Term 261 (2026) — Final Project**

| Name | ID |
|---|---|
| Abdullatif Alsayed | 202332870 |
| Abdullatif Alfalah | 202449120 |

---

## Objectives

Air-quality stations sometimes lose their PM2.5 (fine particulate matter) reading while other sensors keep working. This project asks: **can PM2.5 be estimated from the other measurements recorded at the same hour?**

Specifically, we aim to:

1. Measure how PM2.5 relates to other pollutants, weather, station location and time of year.
2. Build and compare three interpretable regression models: Ordinary Least Squares (OLS), Ridge and Lasso.
3. Recommend a model that station operators and environmental analysts could use as a supplementary estimation tool.

This is **same-hour estimation**, not future forecasting and not a causal study.

## Dataset

[Beijing Multi-Site Air-Quality Data](https://archive.ics.uci.edu/dataset/501/beijing+multi+site+air+quality+data) from the UCI Machine Learning Repository:

- **420,768** hourly observations from **12** monitoring stations, March 2013 – February 2017
- **18** fields: calendar (year, month, day, hour), pollutants (PM2.5, PM10, SO2, NO2, CO, O3), weather (temperature, pressure, dew point, rain, wind speed and direction) and station name
- **Target:** PM2.5 in µg/m³

## Methodology

The project follows the data analytics lifecycle:

1. **Data discovery:** defined the problem, stakeholders and target variable.
2. **Data quality audit:** checked missing values, duplicates, invalid negative readings and records where PM2.5 > PM10 (physically inconsistent).
3. **Data preparation:**
   - Removed duplicates, records with a missing target and inconsistent PM2.5 > PM10 pairs (420,768 → 390,717 rows).
   - Treated negative pollutant, rain and wind values as missing.
   - **Chronological split:** 2013–2015 for training (268,278 rows), 2016 – Feb 2017 for testing (119,723 rows), to avoid leaking information between neighbouring hours.
   - Removed extreme wind-speed outliers (beyond 3 × IQR) from the training set only.
   - Filled missing inputs with training-set mean (numerical) and mode (wind direction).
   - One-hot encoded wind direction and station; added a cold-season flag (November–February).
   - Standardized all inputs using training-set statistics only.
4. **Exploratory analysis:** seven figures covering the target distribution, station coverage, PM10 relationship, station differences, a correlation heatmap and wind/season effects.
5. **Modelling:** fitted OLS as a baseline, then Ridge and Lasso with 6-fold cross-validation to choose the regularization strength (alpha).
6. **Evaluation:** compared models on the held-out test period using MSE, RMSE (primary metric, in µg/m³) and R², against a simple training-mean baseline.

## Key Findings

| Model | Test RMSE (µg/m³) | Test R² |
|---|---|---|
| Training-mean baseline | 82.35 | — |
| OLS | 27.76 | 0.886 |
| Ridge (alpha = 1000) | 27.75 | 0.886 |
| **Lasso (alpha = 0.1)** | **27.67** | **0.887** |

- **All three models greatly outperform the baseline**, cutting the error by about two-thirds.
- **Lasso is the recommended model:** it has the lowest error and is the simplest, setting 10 of 41 coefficients to zero. Its advantage over OLS and Ridge is small.
- **Most informative predictors:** PM10 (correlation 0.887 with PM2.5), CO (0.765) and dew point.
- **Season matters:** average PM2.5 was 98.4 µg/m³ in the cold season versus 72.4 µg/m³ in other months.
- **Wind speed** is negatively correlated with PM2.5 (−0.252), but Lasso drops it once other variables are included, showing the difference between simple correlation and adjusted effects.

### Limitations

- Errors are much larger during severe pollution (RMSE 50.6 µg/m³ when PM2.5 ≥ 150).
- The model produced 6,353 negative (physically impossible) predictions.
- It relies on other sensors working at the same hour, and the data are from 2013–2017 only.

### Recommendations

- Use the model only as a supplementary estimate, not a certified measurement.
- Report errors per station and during high-pollution episodes.
- Validate on newer data before operational use.

## Repository Contents

| File | Description |
|---|---|
| `ISE Final Project Beijing Air Quality.ipynb` | Main project notebook, with all code, figures and saved outputs |
| `Beijing_Air_Quality.zip` | Dataset (compressed `Beijing_Air_Quality.csv`) |
| `README.md` | This file |

## How to Run

1. Clone or download this repository.
2. Unzip `Beijing_Air_Quality.zip` so that `Beijing_Air_Quality.csv` is in the same folder as the notebook.
3. Install the requirements:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn jupyter
   ```
4. Open the notebook and run all cells:
   ```bash
   jupyter notebook "ISE Final Project Beijing Air Quality.ipynb"
   ```

## References

- Zhang, S., Guo, B., Dong, A., He, J., Xu, Z., & Chen, S. X. (2017). *Beijing Multi-Site Air-Quality Data*. UCI Machine Learning Repository. https://doi.org/10.24432/C5RK5G
- Scikit-learn developers. *Linear models*. https://scikit-learn.org/stable/modules/linear_model.html
