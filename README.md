# Weather Forecasting for Bulgaria with ML

[![CI](https://github.com/LuchezarRadenkov/bg-weather-forecast/actions/workflows/ci.yml/badge.svg)](https://github.com/LuchezarRadenkov/bg-weather-forecast/actions/workflows/ci.yml)
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/LuchezarRadenkov/bg-weather-forecast/blob/main/bg_weather_forecast.ipynb)

Next-day weather forecasting for 8 Bulgarian cities from 15 years of daily ERA5 reanalysis data: will it rain tomorrow (classification), and what will the max/min temperature and wind be (regression). The notebook goes from raw API data to tuned models, honest time-based evaluation and a Keras LSTM / Transformer comparison.

**Stack:** Python · pandas · scikit-learn · TensorFlow/Keras · Open-Meteo API · matplotlib

## Highlights

- **Data:** Open-Meteo archive API (ERA5, daily), 8 cities, 2010–2025, cached to CSV
- **Leak-free setup:** chronological split (train ≤ 2021, validation 2022–23, test 2024–25), lag and rolling features built only from the past
- **Baselines first:** persistence ("tomorrow = today") and climatology; every model must beat them
- **Rain classifier:** scikit-learn pipelines (LogReg, Random Forest, HistGradientBoosting), `RandomizedSearchCV` with `TimeSeriesSplit`, decision-threshold tuning on validation, permutation importance
- **Regression:** HGB and Ridge for tmax / tmin / wind
- **Sequence models:** multi-task Keras LSTM and a small Transformer encoder over 14-day windows
- Final comparison of all models on the untouched 2024–25 test set, then a "forecast for tomorrow" cell and saved models

## Results

> Fill in after running the notebook on real data.

| Task | Best model | Metric (test 2024–25) | Baseline |
|---|---|---|---|
| Rain ≥ 1 mm tomorrow | | ROC-AUC / F1 | climatology |
| Max temperature | | MAE °C | persistence |

## Run it

**Colab:** click the badge above and *Run all*.

**Locally:**
```bash
pip install -r requirements.txt
jupyter notebook bg_weather_forecast.ipynb
```

## Notes

- Rain is defined as ≥ 1 mm/day; horizon is 1 day.
- The notebook's explanations are written in Bulgarian (it doubles as my study notes); code and variable names are in English.
- This project grew into a production-style pipeline: see [weather-mlops-pipeline](https://github.com/LuchezarRadenkov/weather-mlops-pipeline).

## Next steps

Neighbouring-city features, hourly data, multi-day horizon, rain amount regression, Streamlit app.
