# Stock Market Prediction

An educational Jupyter notebook exploring historical stock data and machine-learning approaches to time-series prediction.

## Notebook

- [Open the analysis](Stock_market_prediction.ipynb)

The notebook covers data preparation, exploratory analysis, feature creation, model experiments, and prediction evaluation. The exact data source and model results should be read from the notebook output, since they depend on the data and run configuration.

## Run locally

    git clone https://github.com/ankitsingh32/stock_market_prediction.ipynb.git
    cd stock_market_prediction.ipynb
    python -m venv .venv

Activate the virtual environment, then install the notebook dependencies:

    python -m pip install jupyter pandas numpy matplotlib seaborn scikit-learn tensorflow yfinance
    jupyter notebook Stock_market_prediction.ipynb

Some packages may not be needed for every notebook cell. Follow any additional setup noted in the notebook.

## Notes

This is a learning project. Stock-price forecasts are uncertain and this notebook is not investment advice.
