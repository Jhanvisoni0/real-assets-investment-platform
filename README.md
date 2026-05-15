# Real Assets Investment Intelligence Platform

An end-to-end investment analytics platform built on **Databricks** analyzing 
15 real assets (REITs, infrastructure, commodities) across 6 years (2019–2024).

## Architecture
Bronze → Silver → Gold (Medallion Architecture on Unity Catalog Volumes)

## Tech Stack
- **Platform:** Databricks (Unity Catalog, Delta Lake, MLflow)
- **Languages:** Python, PySpark, SQL
- **ML:** Isolation Forest (anomaly detection), Prophet (forecasting)
- **Storage:** Delta Lake on Unity Catalog Volumes
- **Data Sources:** yfinance API, FRED API (Federal Reserve)

## Notebooks
| Notebook | Description |
|---|---|
| 01_Ingestion | Pulls 22,635 rows of market data via API → Bronze Delta tables |
| 02_Silver_Transforms | Computes returns, Sharpe ratio, volatility, drawdown, correlation |
| 03_Gold_Analytics | Portfolio NAV tracking, anomaly flags, macro context join |
| 04_ML_Models | Isolation Forest anomaly detection + Prophet 90-day forecast |

## Key Results
- Portfolio returned **86%** over 6 years ($10K → $18,645)
- **1,131 anomalies** detected (5.0%) — clustered around COVID crash & 2022 rate hikes
- REITs returned **23.26%** annually in low rate environments vs **-8.17%** during rate transitions
- Gold showed only **0.07 correlation** with S&P 500 — confirmed safe haven status

## Author
Jhanvi Soni 
