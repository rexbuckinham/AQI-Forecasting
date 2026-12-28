# AQI-Forecasting
This is a ml proejct that uses arima and lstm time-series models for proactive emission control around Indian Oil refinery cities: Guwahati, Panipat and Haldia
UCS321 · EST Mini Project (Indian Oil): Forecast the Air Quality Index (AQI) around Indian Oil refinery zones, so that emission controls can start before air quality worsens.

**UCS321 · EST Mini Project (Indian Oil)**: Forecast the Air Quality Index (AQI) around Indian Oil refinery zones, so that emission controls can start before air quality worsens.
A time-series forecasting pipeline that predicts daily AQI for **Guwahati, Panipat and Haldia**, comparing a statistical baseline (ARIMA) with a deep sequence model (LSTM), and producing a 30-day forecast for each city.

## Pipeline

```mermaid
flowchart LR
    A[Problem definition] --> B[Data collection]
    B --> C[EDA and visualization]
    C --> D[Pre-processing]
    D --> E[Chronological 80/20 split]
    E --> F[ARIMA and LSTM]
    F --> G[RMSE, MAE, MAPE]
    G --> H[30-day forecast and saved outputs]
    style C stroke:#f26b21,stroke-width:3px
    style D stroke:#f26b21,stroke-width:3px
```

1. **Data**: daily AQI, 3 cities, 8 years (2017 to 2024), 2,922 calendar days per city. Only AQI is used, with no weather or pollutant inputs.
2. **Parse and merge**: read both Excel layouts (monthly grid, or date + AQI columns) and average duplicate dates.
3. **Fill gaps**: reindex to every calendar day, interpolate over time and fill the ends.
4. **Scale and window** (LSTM): MinMaxScaler to 0–1, then 30-day windows with the next day as the target.
5. **Split**: time-ordered, no shuffling. Train: 2,337 days. Test: 585 days (27 May 2023 to 31 Dec 2024).
6. **Models**
   - **ARIMA**: SARIMAX(p,d,q) with no seasonal term. Order chosen by lowest AIC (`auto_arima`, else (1,1,2)). Guwahati (1,1,2), Panipat (1,1,2), Haldia (2,1,2).
   - **LSTM**: LSTM(64) → Dropout(0.2) → Dense(32, ReLU) → Dense(1). Adam, MSE loss, batch size 32, up to 100 epochs, EarlyStopping (patience 10), best-model checkpoint, seed 42.
7. **Forecast**: ARIMA is refit on the full series. The LSTM predicts one day, feeds it back and repeats 30 times.

## How the project addresses the problem brief

| Brief requirement | Implementation |
|---|---|
| Forecast AQI around refinery zones | Separate models for Guwahati, Panipat and Haldia |
| ARIMA and LSTM models | Both fitted on the same data and split |
| Proactive emission control | 30-day forecast per city (days 1 to 7 treated as most reliable) |
| Visualization and pre-processing stages | Trend, seasonality, gap and spike plots; parse, fill, scale, window |

## Results

| City | Model | RMSE | MAE | MAPE |
|---|---|---|---|---|
| Guwahati | ARIMA | 101.61 | 71.34 | 62.64% |
| Guwahati | **LSTM** | **33.89** | **23.53** | **31.27%** |
| Panipat | ARIMA | 64.70 | 47.66 | 41.43% |
| Panipat | **LSTM** | **29.60** | **16.38** | **13.32%** |
| Haldia | ARIMA | 73.93 | 48.68 | 41.90% |
| Haldia | **LSTM** | **23.97** | **14.71** | **18.26%** |

The LSTM has lower error than ARIMA in all three cities, with RMSE 54% to 68% lower.

**Read with care:** this is not a like-for-like comparison. ARIMA is scored on a single forecast of all 585 test days, while the LSTM predicts one day at a time from true history. The LSTM scores describe next-day accuracy, not 30-day accuracy.

## Limitations

- ARIMA and LSTM are scored on different forecast horizons.
- The scaler is fitted on the full series, and test data is used for early stopping, so LSTM scores may be optimistic.
- No weather or pollutant inputs.
- The non-seasonal ARIMA cannot follow the yearly cycle.
- Error accumulates in the recursive 30-day forecast.

## Future Work

- Rolling-origin evaluation for both models
- Train-only scaling and a separate validation set
- SARIMAX or LSTM with weather and PM2.5 inputs
- Prediction intervals and AQI-category alerts

## Tech Stack

- **TensorFlow / Keras**: LSTM
- **statsmodels / pmdarima**: ARIMA and order search
- **scikit-learn**: scaling and metrics
- **pandas / openpyxl**: Excel parsing and time-series handling
-
