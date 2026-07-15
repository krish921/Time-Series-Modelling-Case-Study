# Time-Series-Modelling-Case-Study
German Electricity Load Forecasting
Project Overview

This project analyses and forecasts German electricity demand using hourly load data from January 2015 to October 2020. The objective is to compare statistical, machine-learning and deep-learning forecasting methods using a common two-year test period.

Analysis Workflow

The analysis includes:

Loading and cleaning hourly German electricity-load data
Handling missing values through time-based interpolation
Aggregating hourly observations into daily and weekly demand
Exploratory time-series visualisation
Seasonal decomposition
Augmented Dickey–Fuller stationarity testing
Autocorrelation and partial autocorrelation analysis
First differencing
Model training, forecasting and comparison
Forecasting Models

The following methods are implemented:

Mean forecast
Naive forecast
Drift forecast
Seasonal Naive forecast
SARIMA
SARIMAX with Berlin temperature
SARIMAX with temperature and German holiday information
Random Forest Regressor
Gradient Boosting Regressor
Long Short-Term Memory neural network

The SARIMA search evaluates the required combinations of autoregressive, differencing and moving-average parameters. Time-series cross-validation is used when tuning the regression models.

Evaluation

Models are compared using:

Root Mean Squared Error
Mean Absolute Error
Symmetric Mean Absolute Percentage Error
Percentage improvement over the Seasonal Naive benchmark

The LSTM is trained using hourly observations and its predictions are aggregated to weekly values for comparison with the weekly models.

Requirements

The project requires Python 3 and the following libraries:

pandas
NumPy
Matplotlib
statsmodels
scikit-learn
TensorFlow
requests
holidays
How to Run
Place the electricity-demand dataset in the working directory.
Confirm that the data path in the loading cell is correct.
Run all notebook cells in order.
Allow the SARIMA parameter search and LSTM training to complete.
Review the generated figures and final model-comparison table.
Outputs

The workflow automatically produces:

Exploratory analysis figures
Stationarity-test results
Forecast plots for each model
SARIMA residual diagnostics
LSTM training-loss plots
Final evaluation metrics
A combined weekly forecast comparison
Reproducibility

A fixed random state is used for machine-learning tuning. Chronological train-test splitting is applied throughout, and lagged features are shifted before rolling calculations to reduce data leakage.
