# StockDashDemo

A data analysis and visualization project built to explore stock market data. Developed as a personal project to practice data manipulation and interactive dashboarding in Python.

## Overview

This project uses historical IBOVESPA data from Yahoo Finance to build an exploratory notebook that:
- loads and structures market close prices;
- applies a linear regression model over the historical series;
- creates an interactive Plotly chart with historical values and projected trend points.

## Requirements

- Python 3.x
- yfinance
- pandas
- numpy
- scipy
- plotly
- jupyter

## How to run

1. Clone the repository.
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Run the notebook:
   ```bash
   jupyter notebook
   ```

## Project structure

- `DashBVSP.ipynb`: Main notebook with data loading, regression analysis, and interactive visualization.
- `requirements.txt`: Python dependencies required to run the notebook.
- `README.md`: Project documentation and execution instructions.

## License

MIT
