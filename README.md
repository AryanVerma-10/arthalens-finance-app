# ArthaLens

**A financial analytics studio for Indian bank stocks and beyond.** Pick any listed company (or type any Yahoo Finance ticker), choose a time window, and the app downloads live prices and runs portfolio optimisation, algorithmic-trading back-tests, ARDL, distributed lag, VAR / VECM and GARCH models.

Built for the course *Financial Analytics* (MBA, Trimester V) at SVKM's Narsee Monjee Institute of Management Studies (NMIMS).

| | |
|---|---|
| Mentor | Dr. Neha Chhabra Roy |
| University | SVKM's Narsee Monjee Institute of Management Studies (NMIMS) |
| Team | Aryan Verma, Tanvi Kargutkar, Palak Gupta, Achal Gupta, Pritika Pasrija |

**Live app:** _paste your Streamlit link here after deploying_

## What the app does

Choose companies in the sidebar (HDFC Bank, IndusInd Bank, Axis Bank and Yes Bank are the default; about 100 more are listed and any Yahoo Finance ticker can be added). Every tab has a time window: the last 1 year, the last 5 years, everything since January 2021, or any custom date range.

| Tab | What it shows |
|---|---|
| Overview | Price performance, return and risk table, Sharpe ratio, drawdown, VaR and CVaR, correlation, major economic events |
| Portfolio | Min risk, max Sharpe, max return, equal weight and mean-reversion portfolios; random portfolios and efficient frontier; 1-year vs 5-year comparison; economic event study |
| Algo trading | SMA crossover, triple SMA, MACD, RSI and the SMA + MACD + RSI + volume filter; long, short or both; trading costs and stop-loss |
| ARDL | Automatic lag choice, long-run multipliers, bounds test for cointegration, diagnostics |
| Distributed lag | Restricted vs unrestricted F-test, lambda, mean lag, weighted mean lag, Koyck model, prediction check |
| VAR and VECM | ADF tests, VAR, Granger causality, impulse responses, variance decomposition, Johansen test, VECM |
| GARCH | ARCH-LM test, ARCH, GARCH, GJR-GARCH, EGARCH, volatility forecast, model comparison |
| Recommendation | Rule-based scorecard that combines the other tabs |

## Run it on your own computer

```
pip install -r requirements.txt
streamlit run streamlit_app.py
```

## Deploy it (GitHub, then Streamlit Community Cloud)

1. Create a free account at github.com and a new **public** repository.
2. Upload every file in this folder to the repository (Add file, then Upload files).
3. Go to share.streamlit.io, sign in with GitHub and click **Create app**.
4. Choose your repository, branch `main` and main file `streamlit_app.py`. Under Advanced settings pick Python 3.12.
5. Click **Deploy**. The first start takes a few minutes. Paste the app link at the top of this README.

## Files

| File | Purpose |
|---|---|
| `streamlit_app.py` | The Streamlit interface (all tabs) |
| `fa_analytics.py` | All calculations: data download, portfolio, trading back-tests, ARDL, distributed lag, VAR / VECM, GARCH |
| `fa_config.py` | Group name, mentor, team, company lists, economic factors and events. **Edit this one.** |
| `requirements.txt` | Python packages Streamlit Cloud installs |
| `snapshot_prices.csv` | Optional backup copy of the prices (see below) |

## Notes

- Data come from Yahoo Finance through the `yfinance` library: adjusted closes, sometimes delayed. The app caches downloads for three hours; the **Refresh data** button forces a new download.
- If Yahoo Finance ever blocks the app, open the sidebar section **Backup data for deployment**, download `snapshot_prices.csv` and add it to this repository. The app then falls back to it automatically.
- A start date earlier than November 2020 in the custom range makes the app download extra history.
- Back-tests are in-sample and the recommendation tab is a classroom exercise. **This is not investment advice.**
