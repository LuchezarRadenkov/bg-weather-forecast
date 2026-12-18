# bg-weather-forecast

Next-day weather forecast for 8 cities in Bulgaria from Open-Meteo historical data (2010-2025): will it rain (≥1 mm) and max/min temperature.

Split by time (train up to 2021, val 2022-23, test 2024-25). Compared against simple baselines (tomorrow = today, climatology), then sklearn models and a small LSTM / Transformer in Keras.

## Run

```bash
pip install -r requirements.txt
jupyter notebook bg_weather_forecast.ipynb
```

or open it in Colab.

## Results

| task | baseline | best model |
|---|---|---|
| rain (ROC-AUC) | | |
| tmax (MAE °C) | | |
