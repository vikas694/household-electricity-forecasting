# Household Electricity Forecasting

A Jupyter notebook that predicts how much electricity one household will use the next day. It compares Linear Regression and a small neural network with a simple baseline that repeats yesterday’s usage.

## Data and forecasting approach

The UCI dataset contains minute-by-minute measurements from a single household. The notebook divides each one-minute average power reading in kilowatts (kW) by 60 to get energy in kilowatt-hours (kWh), then sums those values by day. For example, using 1 kW continuously for 60 minutes adds up to 1 kWh. A day needs 1,440 valid, distinct minute readings to count as complete. Incomplete days stay marked as missing so the calendar keeps its gaps.

The model uses four inputs for each forecast. For a **June 8** forecast, the inputs are:

| Input | What it uses |
| --- | --- |
| Yesterday’s usage | June 7’s total |
| Usage one week ago | June 1’s total |
| Seven-day average | The average of June 1–7 |
| Weekend flag | Whether June 8 is a Saturday or Sunday |

The notebook trains on the first 80% of calendar dates and tests on the last 20%. It scores only dates with a complete daily total and all required inputs. Each forecast uses meter readings available through the previous day. During testing, the readings update each day while the trained models stay fixed.

## Models compared

| Method | How it makes a forecast |
| --- | --- |
| Yesterday baseline | Uses yesterday’s total as tomorrow’s forecast. This sets a benchmark that requires no training. |
| Linear Regression | Learns how much weight to give each of the four inputs and adds their contributions. |
| Small neural network | Uses two hidden layers with 16 and 8 units to learn more flexible relationships between the inputs. Its input scaler learns from the training data. |

## Results

| Method | MAE (kWh) | RMSE (kWh) |
| --- | ---: | ---: |
| Yesterday baseline | 4.765 | 6.727 |
| Linear Regression | 4.261 | 5.905 |
| Small neural network | **4.143** | **5.813** |

All three methods were evaluated on the same **196 test dates**. Mean absolute error (MAE) is the average size of a forecast miss. Root mean squared error (RMSE) gives more weight to larger misses.

The neural network’s forecasts missed by **4.14 kWh per day on average**, a **13.0% reduction** in MAE from the baseline. Its MAE was about **0.12 kWh** lower than Linear Regression’s. These scores describe one household and days with complete recent readings.

![Actual and predicted daily electricity usage during the first 30 calendar days of the test period](outputs/forecast_chart.png)

[Full metrics](outputs/metrics.csv) · [Predictions by date](outputs/test_predictions.csv)

## Run the notebook on Windows

1. Open PowerShell in the project folder containing `electricity_forecasting.ipynb` and `requirements.txt`. With Python 3.11 installed, run:

   ```powershell
   py -3.11 -m venv .venv
   .\.venv\Scripts\python.exe -m pip install -r requirements.txt
   ```

2. Download and extract the dataset. Create a `data/raw` folder inside the project and place the extracted file at `data/raw/household_power_consumption.txt`. [Download the UCI dataset](https://archive.ics.uci.edu/static/public/235/individual+household+electric+power+consumption.zip)
3. Start Jupyter from the same PowerShell window:

   ```powershell
   .\.venv\Scripts\python.exe -m notebook
   ```

4. Open **electricity_forecasting.ipynb** in the browser and choose **Run → Run All Cells**. The notebook trains the models and saves the chart, metrics, and predictions in `outputs/`.

If the notebook cannot find the dataset, run `Test-Path .\data\raw\household_power_consumption.txt` from the project folder. It should return `True`.

## Project files

| File | What you’ll find |
| --- | --- |
| [electricity_forecasting.ipynb](electricity_forecasting.ipynb) | Data cleaning, feature creation, model training, evaluation, and checks for data leakage |
| [requirements.txt](requirements.txt) | Python packages used to run the project |
| [outputs/forecast_chart.png](outputs/forecast_chart.png) | Chart comparing the forecasts with actual usage |
| [outputs/metrics.csv](outputs/metrics.csv) | Model scores and the number of test dates |
| [outputs/test_predictions.csv](outputs/test_predictions.csv) | Actual usage and each method’s forecast for every scored date |

## Dataset

Georges Hebrail and Alice Berard, *Individual Household Electric Power Consumption*, UCI Machine Learning Repository. DOI 10.24432/C58K54. Licensed under CC BY 4.0. [Dataset documentation](https://archive.ics.uci.edu/dataset/235/individual+household+electric+power+consumption)
