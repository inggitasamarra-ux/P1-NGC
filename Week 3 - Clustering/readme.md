# NGC Week 3

## Data
Data source: https://www.kaggle.com/datasets/arashnic/cinema-ticket

## Problem
You are a Data Scientist at a cinema brand. You are asked to predict how much sold tickets (total of all movies) per day for the next a week to calculate crew distribution in each studio and FnB stock management.

## Instructions
1. Firstly, you need to state the problem statement and using regression metrics such as mean absolute error as measurable.
2. Before you go further, make sure that you pick the right column and check the datetime column.
3. Perform time series decomposition with correct model and determine the seasonal feature and period.
4. Some models required stationary. You have to analyze whether your data stationary or not. If it isn’t stationary, you need to apply differencing technique.
5. To start your modeling, start from smoothing technique. Choose some models that suitable for your data and calculate the evaluation metric. Don’t forget to divide your data into training and test data.
6. Next, you need to train ARMA or ARIMA model. However, to determine which one you’ll use, you need to determine p, q, d, and seasonal period. To determine the p and q parameters, you have to use ACF and PACF analysis. For d parameter, use differencing technique, and seasonal period you’ve gotten from decomposition.
7. Evaluate all models that you’ve trained and compare, which one is the best.
8. Forecast sold ticket for the next seven days and give suggestions for cinema manager based on the result.

## Submission
1. You can use your previous `h8sdft_ngc_timeseries.ipynb` or create a new file to store your answers in .ipynb or you can create a Google colab notebook.
2. Save this assignment with filename : h8dsft_ngc_timeseries.ipynb.
3. Push your answer into your own GitHub repository.
