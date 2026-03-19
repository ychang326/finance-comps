# finance-comps

## Overview

This project builds a simple comparable company (comps) analysis tool using:

* SEC EDGAR (via edgartools) for financial data
* yfinance for market data

## Features

* Pulls TTM revenue and net income
* Calculates Enterprise Value (EV)
* Computes EV/Revenue and P/E ratios
* Outputs a comps table for selected companies

## Example Companies

* AAPL
* MSFT
* GOOGL

## Tech Stack

* Python
* edgartools
* yfinance
* pandas

## Next Steps

* Improve financial data standardization (XBRL tags)
* Add more companies automatically (SIC-based comps)
* Export results to Excel
* Build API with FastAPI
