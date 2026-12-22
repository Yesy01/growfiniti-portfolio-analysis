# Portfolio Analysis Pipeline

## Overview
This project implements a reproducible pipeline to load transaction-level portfolio data, reconstruct historical positions, integrate market prices, and compute valuation and risk metrics.

The focus is on correctness, transparency, and auditability rather than performance optimization.

---

## Setup

### Environment
Python 3.9+ recommended.

Install dependencies:
```bash
pip install -r requirements.txt
```

## Execution Order 

Run notebooks in order:

- 01_load_and_validate.ipynb

    - Loads raw Excel file

    - Performs schema and data validation

    - Writes cleaned transactions

- 02_positions_from_transactions.ipynb

    - Reconstructs daily positions

    - Builds cash ledger with explicit initial capital

    - Writes daily positions and cash balance

- 03_valuation_weights_risk.ipynb

    - Pulls market prices via yfinance

    - Excludes tickers with missing price history

    - Computes valuation, weights, and risk metrics

    - Produces plots and final CSV outputs

## Assumptions

- Transaction dates are authoritative.

- Positions are end-of-day.

- Short positions are allowed.

- Initial capital is fixed and explicitly stated in Notebook 02.

- Prices are sourced from Yahoo Finance (NSE/BSE suffixes).

## Limitations

- No transaction costs or financing costs.

- No corporate action modeling beyond adjusted prices.

- Risk metrics are computed on total account equity (securities + cash).