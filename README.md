# 30-Minute-Ahead Blood Glucose Prediction (LSTM)

Team project forecasting blood glucose with a stacked LSTM (TensorFlow/Keras).

## My part: data pipeline (Python, pandas)
- Processed 233,000 CSV files from FreeStyle, Medtronic and Fitbit devices
- Mapped Spanish column headers to a common schema
- Aligned time series to a 5-minute grid with backward-looking merges
- Interpolated short gaps (including heart rate and steps) and removed long gaps
- Checked model results

## Result
The team's model reduced test RMSE by 11% against a persistence baseline (7.79 vs 8.78 mg/dL). The split is time-based within each patient, so this does not measure performance on unseen patients.

*Patient data is not included in this repository.*
