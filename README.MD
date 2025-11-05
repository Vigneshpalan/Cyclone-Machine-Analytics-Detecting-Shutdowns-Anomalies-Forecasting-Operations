# Cyclone Anomaly Detection and Forecasting Pipeline

## Overview

This project analyzes cyclone operational data for anomaly detection and forecasting. It includes data cleaning, clustering, shutdown period detection, anomaly event reporting, and multi-step forecasting using Random Forest and GRU models.

## Features

- Preprocessing: Interpolation, outlier removal (z-score), and resampling.
- Time series visualization for weekly and yearly data samples.
- Shutdown period detection and visualization.
- Clustering with KMeans and DBSCAN using engineered features.
- Anomaly detection per cluster using Isolation Forest.
- Aggregation of anomaly points into events with CSV report and saved plots.
- Multi-step forecasting of cyclone inlet gas temperature using Random Forest and GRU.
- Forecast evaluation with RMSE and MAE metrics.
- Visual comparison of true vs predicted temperatures.

## Requirements

- Python 3.x
- pandas
- numpy
- scipy
- scikit-learn
- matplotlib
- seaborn
- torch (PyTorch)

Install dependencies:


## Usage

1. Prepare input data as an Excel file `data.xlsx` with a `time` column and cyclone features.
2. Run the notebook or script to preprocess data, detect shutdowns, and perform clustering.
3. Use `detect_anomalies_save_and_plot` function on clustered data to get anomaly events CSV and plots.
4. Train and evaluate forecasting models (Random Forest and GRU) with lagged features and multi-step targets.
5. Review performance metrics and visualize true vs predicted time series.
6. Explore generated outputs in `output`, `Plot`, and `anomalies` folders.

## Function Highlights

- `detect_anomalies_save_and_plot(clustering_df, selected_features)`: Performs anomaly detection, event aggregation, saves event summary to CSV, and generates plots.
- GRU model defined with PyTorch for multi-step forecasting.
- Feature engineering includes lag, delta, rolling mean, and rolling std.

## Output Files

- `summary_stats.xlsx`, `correlation_matrix.xlsx`
- Shutdown periods CSV: `shutdown_periods.csv`
- Clustering summaries and frequency plots.
- Anomaly detection results CSV: `anomalies/anomalous_periods.csv`
- Anomaly event plots in `anomalies/`
- Forecasts CSV: `forecasts.csv`
- Various visualizations in `Plot/`

## License

MIT License

---

For questions or collaborations, feel free to reach out.
