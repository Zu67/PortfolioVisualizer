# PortfolioVisualizer

A set of Python scripts from 2024 for looking at investment portfolios. They read brokerage transaction exports, work out holdings and average cost over time, pull prices from Yahoo Finance, and calculate market value and gain or loss. Other scripts generate sample transactions and plot returns.

These are exploratory scripts rather than a finished app, and some are incomplete. Several expect input CSV files in the working directory, and those files are not included in the repo.

## Scripts

| Script | What it does |
| --- | --- |
| `scripts/robinhood_portfolio_manipulation.py` | Reads a Robinhood activity export, builds daily holdings and average cost per symbol, and joins adjusted closes to get market value and gain or loss. |
| `scripts/portfolio_calculation_quinn.py` | Similar holding cost and average price calculation from a Robinhood export, joined to adjusted closes. |
| `scripts/schwab_portfolio_manipulation.py` | Holding cost and average price calculation from a Schwab export, keeping only buy and sell rows. |
| `scripts/PortfolioVisualizerInGit.py` | Downloads about 300 days of VTI and SPY prices, followed by unfinished code for ETF constituent breakdowns by sector and rolling metrics such as Sharpe, Treynor, and Jensen's alpha. As committed, it stops partway with a NameError. |
| `scripts/PortfolioData` | Plots cumulative returns from a local price CSV. |
| `scripts/Data Generator.py` | Writes synthetic buy and sell transactions to a CSV for testing. |
| `scripts/plaid_quickstart.py` | Setup notes for the public Plaid quickstart. |

`data/ETF Constituent Data - Examples.csv` holds sample ETF constituent data. `quickstart` is a link to the [plaid/quickstart](https://github.com/plaid/quickstart) repo.

## Run

```bash
pip install pandas matplotlib yfinance faker
python "scripts/Data Generator.py"
```

Run the other scripts from the repo root with the input CSV they expect in the working directory.
