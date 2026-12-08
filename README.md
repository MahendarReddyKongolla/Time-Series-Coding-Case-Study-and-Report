# Time-Series-Coding-Case-Study-and-Report
# Household Electricity Consumption Forecasting Using Statistical, Machine Learning and Time-Series Foundation Models


## Project Overview

This project investigates household electricity demand forecasting using traditional benchmark models, statistical forecasting, machine learning and a pre-trained time-series foundation model.
The primary objective is to forecast hourly electricity consumption over a 24-hour horizon and compare model performance based on accuracy, uncertainty, interpretability and practical applicability.

## Dataset
The Individual Household Electric Power Consumption dataset is obtained from the UCI Machine Learning Repository.
- Original observations: 2,075,259
- Electrical variables: 7
- Data collection period: December 2006 – November 2010
- Original sampling frequency: 1 minute
- Resampled frequency: 1 hour
- Final observations: 34,587
- Training observations: 34,251
- Testing observations: 336
- Forecast horizon: 24 hours


## Project Methodology
1. Dataset collection and inspection
2. Data cleaning and missing-value treatment
3. Hourly resampling and seasonal imputation
4. Exploratory data analysis
5. Stationarity and autocorrelation analysis
6. Traditional benchmark forecasting
7. SARIMA and SARIMAX modelling
8. Feature engineering and XGBoost forecasting
9. TimesFM foundation model forecasting
10. Model evaluation and comparative analysis
11. Future electricity demand forecasting

## Forecasting Models
### Traditional Benchmark Models
- Mean
- Naive
- Daily Seasonal Naive
- Weekly Seasonal Naive
- Drift

### Statistical Models
- SARIMA (6,1,1)(1,0,0,24)
- SARIMAX with electrical variables
- SARIMAX with calendar-based variables

### Machine Learning Model
- XGBoost Regressor
The XGBoost model incorporates 21 input features, including historical lags, rolling-window averages, historical electrical measurements, calendar-based features and forecast horizon.

### Foundation Model
- Google TimesFM 2.5 (200M parameters)
TimesFM generates zero-shot forecasts using the previous 2,048 hourly observations without dataset-specific training or fine-tuning.

## Evaluation Strategy
All models are evaluated using 14 non-overlapping rolling 24-hour forecast windows across the same chronological testing period.
The following evaluation metrics are used:
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- Mean Absolute Percentage Error (MAPE)
- Mean Absolute Scaled Error (MASE)

RMSE is selected as the primary model comparison metric.

## Model Performance
| Model | MAE | RMSE | MAPE (%) | MASE |
|---|---:|---:|---:|---:|
| Mean | 0.6684 | 0.8298 | 97.93 | 1.0497 |
| Naive | 1.1406 | 1.3465 | 216.74 | 1.7913 |
| Daily Seasonal Naive | 0.5765 | 0.8953 | 74.61 | 0.9053 |
| Weekly Seasonal Naive | 0.5690 | 0.8275 | 70.23 | 0.8936 |
| Drift | 1.1404 | 1.3463 | 216.69 | 1.7909 |
| SARIMA | 0.6168 | 0.7802 | 100.42 | 0.9687 |
| SARIMAX (Time-Based) | 0.5828 | 0.7511 | 91.48 | 0.9153 |
| XGBoost | 0.4720 | 0.6364 | 70.77 | 0.7412 |
| **TimesFM** | **0.1656** | **0.2227** | **19.90** | **0.2601** |
| SARIMAX (Electrical) | 0.0219 | 0.0329 | 2.83 | 0.0343 |

**Note:** Electrical SARIMAX uses observed future electrical measurements and represents conditional forecasting. Therefore, it is excluded from the genuine forecasting model ranking.

## Key Findings
- Weekly Seasonal Naive achieved the strongest benchmark performance.
- Time-based SARIMAX reduced RMSE by 9.23% compared with the strongest benchmark.
- XGBoost achieved an RMSE reduction of 23.09% compared with Weekly Seasonal Naive.
- TimesFM achieved the strongest genuine forecasting performance across all four evaluation metrics.
- TimesFM reduced RMSE by approximately 73.09% compared with Weekly Seasonal Naive.
- Error diagnostics revealed that TimesFM exhibited lower error variability, minimal forecasting bias and weaker remaining temporal dependencies.

## Running the Project
1. Clone or download this repository.
2. Open the Jupyter notebook in Google Colab or Jupyter Notebook.
3. Install the required dependencies.
4. Execute all notebook cells sequentially.
5. Review the generated visualisations, forecasts and evaluation results.


## Conclusion
TimesFM demonstrated the strongest genuine forecasting performance within the selected testing period, highlighting the potential of pre-trained time-series foundation models for household electricity demand forecasting.
XGBoost provides a practical alternative when feature-level interpretation is important, while Weekly Seasonal Naive remains suitable for simple and computationally efficient forecasting applications.
Further validation across unseen households and longer testing periods is necessary before practical deployment.

