# Daily Stock Closing Price Prediction Using LSTM and XGBoost

Comparative time-series forecasting of 5 major Indian listed stocks (2011–2021) using Multivariate LSTM (Deep Learning) and XGBoost (Gradient Boosting), supported by exploratory analysis across major market events including **Demonetization** and **COVID-19**.

**Author:** Denis Roystan Richard Dalmeida

> **Note:** This thesis was developed in **2021** as part of the final-year Master's project via **IIIT-B** (International Institute of Information Technology Bangalore) and **LJMU** (Liverpool John Moores University) through **upGrad**.

## Quick Links

- **Notebook:** [`notebooks/stock_price_prediction_lstm_xgboost.ipynb`](notebooks/stock_price_prediction_lstm_xgboost.ipynb)
- **Thesis Report (PDF):** [`report/thesis_report.pdf`](report/thesis_report.pdf)
- **Slide Deck (PPTX):** [`presentation/thesis_presentation.pptx`](presentation/thesis_presentation.pptx)
- **Video Presentation:** [`presentation/thesis_video_presentation.mp4`](presentation/thesis_video_presentation.mp4) · [Watch on Vimeo](https://vimeo.com/590580425)

## Dataset Overview

Ten years of daily historical stock data (January 2011 – January 2021) across 5 companies from different sectors of the Indian market:

| Company | File |
|---|---|
| Adani Ports & SEZ Ltd | `data/adani_ports.csv` |
| Glenmark Pharmaceuticals Ltd | `data/glenmark_pharma.csv` |
| Indiabulls Housing Finance Ltd | `data/indiabulls_housing.csv` |
| Infosys Ltd | `data/infosys.csv` |
| Maruti Suzuki India Ltd | `data/maruti_suzuki.csv` |

## Methodology

1. **Exploratory Data Analysis (EDA):** Boxplots, scatter plots, closing price & volume trends, candlestick charts during Demonetization and COVID-19, RSI, moving averages (20/50/100/200-day), daily returns, and price–volume correlation heatmaps.
2. **Preprocessing:** Feature selection (`Close Price`, `WAP`, `Spread High-Low`, `Spread Close-Open`, moving averages), `MinMaxScaler` normalization, and chronological train–test split.
3. **Modeling:**
   - **Multivariate LSTM (Keras):** Two stacked LSTM layers (400 units each) with 50-day lookback window across 8 features, followed by Dense layers.
   - **XGBoost:** Tuned with 5-fold `GridSearchCV` over 16 hyperparameter combinations (80 fits per stock).
4. **Evaluation:** Compared using R², RMSE, MAPE, and MBE.

## Results Summary

| Company | LSTM R² | LSTM RMSE | LSTM MAPE | XGBoost R² | XGBoost RMSE | XGBoost MAPE |
|---|---:|---:|---:|---:|---:|---:|
| Adani Ports & SEZ | 0.98 | 7.31 | 0.02 | 0.97 | 8.96 | 0.01 |
| Glenmark Pharma | 0.97 | 15.38 | 0.03 | 0.93 | 21.19 | 0.05 |
| Indiabulls Housing | 0.98 | 10.54 | 0.04 | 0.76 | 33.72 | 0.16 |
| Infosys | 0.91 | 51.70 | 0.06 | 0.37 | 133.51 | 0.15 |
| Maruti Suzuki | 0.98 | 119.72 | 0.01 | 0.99 | 60.06 | 0.01 |

### Visual Highlights

| COVID-19 Candlestick Plot | LSTM Prediction (Adani Ports) | XGBoost Prediction (Adani Ports) |
|---|---|---|
| ![COVID-19 Candlestick Sample](images/covid_candlestick_sample.png) | ![LSTM Prediction](images/lstm_prediction_adani_ports.png) | ![XGBoost Prediction](images/xgboost_prediction_adani_ports.png) |

## Repository Structure

```text
stock-price-prediction-lstm-xgboost/
├── README.md
├── requirements.txt
├── .gitignore
├── data/
│   ├── adani_ports.csv
│   ├── glenmark_pharma.csv
│   ├── indiabulls_housing.csv
│   ├── infosys.csv
│   └── maruti_suzuki.csv
├── notebooks/
│   └── stock_price_prediction_lstm_xgboost.ipynb
├── report/
│   └── thesis_report.pdf
├── presentation/
│   ├── thesis_presentation.pptx
│   └── thesis_video_presentation.mp4
└── images/
    ├── covid_candlestick_sample.png
    ├── lstm_prediction_adani_ports.png
    └── xgboost_prediction_adani_ports.png
```

## Key Findings

- **LSTM outperforms XGBoost overall** across volatile and trending stocks (notably Infosys and Indiabulls Housing), demonstrating the strength of sequence-based deep learning for daily price forecasting.
- **Volume traded and VWAP (WAP)** correlate strongly with closing price movements.
- **Major macroeconomic shocks** (Demonetization and COVID-19) visibly shifted volatility and price trajectories across all 5 stocks.

## Getting Started

```bash
pip install -r requirements.txt
jupyter notebook notebooks/stock_price_prediction_lstm_xgboost.ipynb
```
