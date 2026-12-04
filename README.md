# Household Electricity Forecasting

Predict the next calendar day's electricity use in kWh for one household. The notebook teaches the workflow alongside the code, from minute readings to a comparison of a baseline, Linear Regression, and a small feedforward neural network.

## Run on Windows

1. Open PowerShell in the extracted project folder. With Python 3.11 installed, run:

   ```powershell
   py -3.11 -m venv .venv
   .\.venv\Scripts\python.exe -m pip install -r requirements.txt
   New-Item -ItemType Directory -Force data/raw
   ```

2. Download and extract the [UCI dataset ZIP](https://archive.ics.uci.edu/static/public/235/individual+household+electric+power+consumption.zip). Put the extracted text file at `data/raw/household_power_consumption.txt`.
3. Run `.\.venv\Scripts\python.exe -m notebook` from the same PowerShell window. Open `electricity_forecasting.ipynb` and choose **Run All**.

The charts, metrics, and dated predictions are written to `outputs/`. The ZIP includes those outputs from the verified run. Download the raw readings separately to rerun the notebook.

## Verified results

Scores cover the same 196 eligible test dates.

| Method | MAE (kWh) | RMSE (kWh) |
|---|---:|---:|
| Yesterday baseline | 4.76 | 6.73 |
| Linear regression | 4.26 | 5.90 |
| Small neural network | 4.14 | 5.81 |

## Interview practice

**Why is this a regression problem?**  
The target is a continuous number, the next day's total energy in kWh. The prediction is a quantity you can compare directly with the meter reading.

**Why divide readings by 60?**  
The meter reports average power in kW for each one-minute interval. One minute is one sixtieth of an hour. Multiplying power by that duration yields kWh, and adding those values gives a daily total.

**How did you prevent leakage?**  
For a date D I only used usage up through D−1 plus D's known weekend flag. I shifted the series before computing the seven-day average, split chronologically, and fit the neural network's scaler on training data only.

**Why can you use actual values from earlier test dates?**  
Every row represents a fresh one-day-ahead prediction. By the time I predict Wednesday, Tuesday's meter total is available. Model weights remain fixed during the evaluation.

**Why keep rejected days in the calendar?**  
A row shift on a series with missing dates removed could take a reading from two days ago and label it yesterday. Keeping gaps as missing makes each lag refer to the right date.

**Why try a neural network here?**  
I wanted to check whether nonlinear interactions between recent usage and the weekend flag improved predictions. I used a small network because I only had hundreds of eligible training days. I compared it with Linear Regression on the same dates and reported the measured results.

**How would you improve the project?**  
I'd first add a same-weekday-last-week baseline and use several chronological validation windows to test changes. Then I'd check whether weather forecasts available at prediction time add useful information.

## Dataset credit

Georges Hebrail and Alice Berard, *Individual Household Electric Power Consumption*, UCI Machine Learning Repository, DOI 10.24432/C58K54, CC BY 4.0. The project uses the timestamp and global active power columns and aggregates the readings into daily energy totals. [Dataset documentation](https://archive.ics.uci.edu/dataset/235/individual+household+electric+power+consumption)
