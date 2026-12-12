# Financial Tear Sheet
- A tear sheet in finance is a concise, one-page financial document providing a snapshot of a company’s or fund’s key metrics, performance, and valuation. Designed for quick reading, it enables investors to evaluate an asset.
- Built a financial tear sheet (one-page company profile) for Indian listed companies covering key Financial Metrics, Financial Ratios, Share
Price, Volume Trends, Shareholding pattern and Capital Structure.
- Sourced & automated historical financial data from Financial Platforms, Databases using Python scripts to extract & pull data directly into
the model, removing manual data entry and developed the model as a reusable template.<br>
***This is an EDUCATIONAL project and NOT a recommendation to buy or sell. Conduct your own research and due diligence before making any financial decisions.***

---

# Python Script
## NSE Historical Stock Data Downloader (`Company Name`)

Downloads historical market data for `Listed Company on Yahoo Finance` using `yfinance` and exports it to a CSV file.<br>
*TATA Motors Passenger Vehicles as an example.*
## Requirements

- Python 3 (Anaconda or virtual environment)
- `yfinance` and `pandas`

## Usage

Run the following code in a Jupyter Notebook cell:

```python
import sys

# 1. Install yfinance into the active Jupyter kernel environment
!{sys.executable} -m pip install -q yfinance

import pandas as pd
import yfinance as yf

ticker = "TMPV.NS"
start_date = "1991-01-02"
end_date = "2026-09-19"

# 2. Fetch historical data
data = yf.download(ticker, start=start_date, end=end_date, auto_adjust=False)

if isinstance(data.columns, pd.MultiIndex):
  data.columns = data.columns.get_level_values(0)

# 3. Save to CSV
if not data.empty:
  csv_filename = f"{ticker}_historical_data.csv"
  data.to_csv(csv_filename)
  print(f"Data saved to {csv_filename}")
```

## Output

Saves `TMPV.NS_historical_data.csv` in your working directory.
