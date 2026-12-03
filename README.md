# Financial-volatility-modelling
This Jupyter notebook explores daily equity prices, log returns, and volatility clustering using historical stock data from Alpha Vantage, alongside test-driven data access components (AlphaVantageAPI and SQLRepository) backed by SQLite.
# Overview
The notebook walks through data ingestion, exploratory analysis, and repository/API verification using two BSE tickers—Ambuja Cements (AMBUJACEM.BSE, 5,225 daily records from 2005-01-03 to 2026-03-20) and Suzlon Energy (SUZLON.BSE, 5,031 records inserted into SQLite).  

# Key Steps Covered

Environment & Dependencies: Installs or checks packages including arch, fastapi, and uvicorn, and imports data, plotting, and econometric utilities (pandas, numpy, matplotlib, statsmodels, sqlite3, joblib, requests).

Mocked API Fetching & CSV Export: Activates mock_alpha (activate_mock() / deactivate_mock()), queries Alpha Vantage's TIME_SERIES_DAILY endpoint (outputsize=full), parses the JSON payload into a chronologically sorted DatetimeIndex DataFrame (open, high, low, close, volume), and exports data/ambuja_cement.csv.

Return & Volatility Analysis: Computes daily log returns (np.log(close / close.shift(1))), plots daily closing prices alongside log returns, reports descriptive statistics (including skewness and excess kurtosis), and plots a 21-day rolling standard deviation (rolling(21).std()) to highlight volatility clustering.

Test-Driven Data Classes: Instantiates and validates AlphaVantageAPI (get_daily) and SQLRepository (insert_table with if_exists="replace" and read_table with limit=2500) against a stocks.sqlite database.

# Project Structure & Expected Local Modules
To run this notebook end-to-end as written, ensure your working directory includes the expected local modules and data folder:
Path	                                                         Role in Notebook
data/ambuja_cement.csv                         Saved CSV snapshot of AMBUJACEM.BSE daily OHLCV data (5225 x 5) 
stocks.sqlite                                  SQLite database file used by SQLRepository to store stock tables   
mock_alpha.py                                  Provides activate_mock() and deactivate_mock() to intercept/restore HTTP requests   
data.py                                        Implements AlphaVantageAPI and SQLRepository   
config.py                                      Exposes settings imported at notebook startup   
