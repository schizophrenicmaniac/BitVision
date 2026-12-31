# BitVision

BitVision forecasts the next day's Bitcoin closing price from daily OHLCV data (open, high, low, close, volume). It has two parts: a set of notebooks that compare nine models, and a Streamlit dashboard for exploring the data and running the final Ridge regression model.

The dashboard is live at [bitvision-iitj.streamlit.app](https://bitvision-iitj.streamlit.app/).

![BitVision home page with the latest price, recent changes and a 30-day chart](docs/screenshots/home.png)

## Contents

- [Dashboard](#dashboard)
- [Getting started](#getting-started)
- [Dataset](#dataset)
- [How the model works](#how-the-model-works)
- [Results](#results)
- [Using your own data](#using-your-own-data)
- [Project structure](#project-structure)
- [Limitations](#limitations)
- [Team](#team)

## Dashboard

| Page | What it does |
| --- | --- |
| Home | Shows the latest close, 7-day and 30-day changes, a 30-day chart and 52-week statistics |
| Price Charts | Draws candlestick or line charts for any date range, with summary statistics |
| Technical Analysis | Plots RSI and MACD, with optional SMA, EMA and Bollinger Band overlays and adjustable parameters |
| Predictions | Compares predicted and actual next-day closes and reports MAE, RMSE and an error summary |
| Data Explorer | Displays the training and testing tables |
| Inference | Predicts the next close from one set of OHLCV values or from an uploaded CSV |

![Technical Analysis page with price and RSI charts](docs/screenshots/technical_analysis.png)

![Predictions page comparing actual and predicted closing prices](docs/screenshots/predictions.png)

## Getting started

You need Python 3 with `pip` and `venv`. The requirements include PyTorch and Jupyter for the notebooks, so the first install is a large download.

```bash
git clone https://github.com/schizophrenicmaniac/BitVision.git
cd BitVision
python -m venv venv
```

Activate the environment on Linux or macOS:

```bash
source venv/bin/activate
```

Or on Windows:

```powershell
.\venv\Scripts\activate
```

Install the dependencies and start the dashboard:

```bash
pip install -r requirements.txt
streamlit run app/Home.py
```

Streamlit prints a local address, usually `http://localhost:8501`.

To work with the notebooks, run `jupyter notebook` in the same environment and open a file from `notebooks/`. They load the data through relative paths, so keep them in their current folders.

## Dataset

Both files in `data/` contain daily Bitcoin prices with the columns Date, Open, High, Low, Close, Volume and Market Cap.

| File | Rows | Period |
| --- | --- | --- |
| `bitcoin_price_Training.csv` | 1,556 | 28 April 2013 to 31 July 2017 |
| `bitcoin_price_testing.csv` | 7 | 1 to 7 August 2017 |

## How the model works

The model predicts the next day's return, and the app converts that into a price:

```text
predicted next close = today's close x (1 + predicted return)
```

It uses four features, all calculated from the closing price:

| Feature | Meaning |
| --- | --- |
| `Return_1d` | Change over the last day |
| `Return_3d` | Change over the last three days |
| `SMA_7_diff` | Distance from the 7-day moving average, relative to that average |
| `Volatility_7` | Standard deviation of daily returns over the last seven days |

The final model is scikit-learn's `Ridge` with `alpha=100.0`. It is trained on the first 80% of the training file in date order and tested on the remaining 20%, without shuffling. The trained model is saved as `models/bitcoin_ridge_model.pkl`.

The full pipeline is in `notebooks/experiments/final_pipeline.ipynb`, and `notebooks/model_explainability.ipynb` examines the model with SHAP.

## Results

Every model was tested on the last 20% of the training file, from late September 2016 to July 2017. RMSE is in US dollars. Directional accuracy is the share of days on which the model got the direction of the price right. The Sharpe ratio is annualized and comes from a simple strategy that follows the predicted direction, with no trading costs.

| Model | RMSE | Directional accuracy | Sharpe ratio |
| --- | --- | --- | --- |
| Ridge (alpha = 100) | 68.91 | 63.2% | 2.94 |
| Gradient boosting | 68.87 | 52.9% | 1.22 |
| MLP | 69.90 | 58.7% | 2.17 |
| Gaussian naive Bayes | 70.34 | 40.6% | -1.77 |
| Decision tree | 70.42 | 57.4% | 1.72 |
| LSTM | 72.09 | 58.7% | 1.23 |
| 1D CNN | 72.12 | 59.1% | 1.79 |
| GRU | 72.77 | 59.4% | 2.35 |
| SVR (RBF kernel) | 78.48 | 51.9% | 0.71 |

The neural networks look back over seven days, so their test set is slightly shorter (303 days instead of 310).

The table shows the outputs saved in the notebooks. Rerunning them can give different numbers for SVR and the neural networks, depending on library versions and hardware.

These figures need context. Bitcoin rose on 63.2% of the days in the test period, and the Ridge model predicted a rise on every one of them. Its directional accuracy and Sharpe ratio are therefore the same as those of buying and holding. Its RMSE is also close to the 69.17 you get by assuming that tomorrow's price equals today's. The strong regularization keeps the model near the average daily return, which makes it stable but gives it little predictive power of its own.

## Using your own data

On the Inference page you can upload a CSV with at least 40 rows. It needs Open, High, Low and Close columns. Date and Volume are optional.

To make a dataset available on the other pages, add the CSV to `data/`. The app also supports `data/raw/` and `data/processed/`. If either folder exists, the app reads that type of data only from there.

## Project structure

```text
BitVision/
├── app/
│   ├── Home.py                 Dashboard entry point
│   ├── pages/                  Other dashboard pages
│   ├── components/             Plotly charts and metric cards
│   └── utils/                  Data loading, indicators, features and inference
├── data/                       Training and testing CSV files
├── models/                     Trained Ridge model
├── notebooks/
│   ├── eda.ipynb               Exploratory analysis
│   ├── model_explainability.ipynb
│   └── experiments/            Classical, deep learning and final Ridge notebooks
├── docs/
│   ├── presentation.pdf        Project slides
│   └── screenshots/            Images used in this README
└── requirements.txt
```

## Limitations

- The data ends in August 2017, and the app does not fetch live prices.
- By default, the Predictions page uses the training file, so its error figures include days the model was trained on.
- When you enter a single set of values on the Inference page, the app generates the earlier days it needs by scaling your values. The result is a demonstration of the model and not a real forecast.
- The project is for learning and is not financial advice.

## Team

- Divyansh Yadav: final model pipeline, Streamlit app and deployment
- Akhil Dhyani: exploratory analysis, data cleaning, feature engineering and explainability
- Harshit: classical machine learning experiments
- Gaurang Goyal: deep learning experiments
