# Spatio-Temporal AQI Prediction

Modelling hourly air pollutant levels in Delhi. The current work covers the **temporal** side: forecasting CO concentration at a single monitoring station by combining seasonal regression with ARMA modelling of the residuals. Spatial prediction across stations is the next step.

## Approach

```
CO(t) = seasonal component(t) + ARMA residual(t)
```

1. **Seasonal regression (OLS)** on sine and cosine terms with daily (24 h) and yearly (8760 h) periods.
2. **ARMA on the residuals** to capture short-term autocorrelation. Orders (1,1), (2,1) and (3,1) are compared, and ARMA(1,1) is used for the combined model.
3. **Diagnostics**: residual plots, histogram, ACF and PACF.

The notebook also tries a dummy-variable regression (day of year and hour) as an alternative way to remove seasonality.

## Data

- Hourly readings from one station: PM2.5, PM10, NOx, SO2, CO and O3
- Full series: January 2010 to March 2023
- Modelling window: January 2020 to 1 March 2023 (27,072 observations after dropping missing CO values)

The data is **not included** in this repository. Place the file at `station_data/data_station1.csv`. It needs a `co` column and exactly one row per hour from `2010-01-01 00:00` to `2023-03-31 23:00`, because timestamps are generated in the notebook rather than read from the file.

## Results

| Model | Evaluation | R² |
|---|---|---|
| Seasonal regression only | In-sample | 0.132 |
| Seasonal + ARMA(1,1) | In-sample | 0.910 |
| Seasonal + ARMA(1,1), 80/20 chronological split | Train | 0.907 |
| Seasonal + ARMA(1,1), 80/20 chronological split | Test, one hour ahead* | 0.924 |

Most of the explanatory power comes from the ARMA term, i.e. from recent CO levels.

| Residual model | AIC |
|---|---|
| ARMA(1,1) | 41755 |
| ARMA(2,1) | 41460 |
| ARMA(3,1) | 41439 |

\*Each test prediction uses the observed values up to the previous hour. The ARMA coefficients are also re-estimated on train and test data together, so this score is not fully out-of-sample. It does not measure multi-day forecast accuracy.

## Repository structure

| File | Description |
|---|---|
| `Untitled3.ipynb` | Data preparation, modelling and evaluation |
| `map_generator.pdf` | Reference R code by Arnab Hazra: station locations, prediction grid and inverse distance weighting for PM2.5 |

## Getting started

```bash
git clone https://github.com/10vi-3008/Spatio-Temporal-AQI-Prediction.git
cd Spatio-Temporal-AQI-Prediction
pip install pandas numpy matplotlib statsmodels scikit-learn jupyter
jupyter notebook Untitled3.ipynb
```

## Limitations and next steps

- Keep ARMA coefficients fixed from the training set when scoring the test set (`arma_fit.apply(full_residual)`).
- Evaluate multi-step forecasts. The notebook generates a 168-hour forecast but does not score it.
- Compare against a persistence baseline (next hour = current hour).
- Align the forecast time index with the original timestamps, since dropping missing rows can shift the seasonal terms.
- Extend to multiple stations and predict at unmonitored locations.
