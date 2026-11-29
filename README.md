🌦️ Weather Forecasting Using Machine Learning

Project Overview
This project uses historical weather data and Ridge Regression to predict the maximum temperature for the following day. It incorporates time-series analysis, data preprocessing, feature engineering and backtesting to evaluate forecasting performance.
Objectives
- Analyze historical weather patterns.
- Predict next-day maximum temperature.
- Engineer rolling and seasonal weather features.
- Evaluate predictions using historical data.
Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Google Colab / Jupyter Notebook
Dataset
The project uses Weather1.csv, a historical weather dataset with the following key fields:
Feature	Description
DATE	Date of observation
TMAX	Maximum temperature
TMIN	Minimum temperature
PRCP	Precipitation


Methodology
1. Data preprocessing: Remove columns with 5% or more missing values, forward-fill missing observations and convert dates into datetime format.
2. Target creation: Use the following day's maximum temperature as the prediction target.
3. Model development: Train a Ridge Regression model with alpha = 0.1.
4. Feature engineering: Calculate 3-day and 14-day rolling averages, relative differences, and expanding monthly and day-of-year averages.
5. Backtesting: Use an expanding training window, starting with 3,650 observations and testing in blocks of 90 observations.
6. Evaluation: Calculate Mean Absolute Error (MAE) and analyze absolute prediction errors.
Model Evaluation and Visualization
- Actual versus predicted temperature plots.
- Mean Absolute Error (MAE).
- Absolute prediction error distribution.
- Historical precipitation visualization.
- Comparison of baseline and feature-engineered models.
Installation and Usage
Install the required libraries:
pip install pandas numpy scikit-learn matplotlib
Open the project notebook in Google Colab, upload Weather1.csv and run the cells sequentially. For local execution, replace /content/Weather1.csv with the appropriate local dataset path.
Limitations and Future Scope
- Remove the final observation with an unknown next-day target rather than forward-filling it.
- Ensure dates are sorted chronologically and avoid target overlap at training/test boundaries.
- Handle division by zero when calculating relative differences.
- Compare performance with additional forecasting models such as Random Forest, LSTM and GRU.
- Integrate live weather data and develop an interactive forecasting dashboard.
Conclusion
This project demonstrates the application of machine learning and time-series feature engineering to historical weather forecasting. Ridge Regression provides a baseline for evaluating and developing more advanced temperature prediction models.
