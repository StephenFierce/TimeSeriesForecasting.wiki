## Loading in data
In order for the script to work with the rest of the code, it is important that the data is formatted correctly. The data that is loaded in needs to be in a JSON file and have the following shape:

A timestamp column (named: 'timestamp'), in the following format (standard format in OR): 2022-06-22 14:30:45.137
A value column (named: 'value') with only numbers.
 

## Sampling
The data is resampled so that timestamps have a regular interval between them. The default for the frequency is 30min, which means datapoints have 30 minutes between them. If data comes in about each minute, this can be changed to 1min to better fit the actual data.

 

## Explanation of files
> The model training files are located in the `model_training` directory.

Future_forecastV0.1: First try at truly predicting into the future. It technically works, but the abysmal accuracy makes this pretty much useless.

solar_model_arima: A script with the ARIMA model to forecast solar panel data.

Multivar_LSTM: Contains the LSTM model.

 

## Relevant sources
Resampling: https://machinelearningmastery.com/resample-interpolate-time-series-data-python/

LSTM tutorial: https://machinelearningmastery.com/multivariate-time-series-forecasting-lstms-keras/

Future forecast: https://towardsdatascience.com/time-series-prediction-beyond-test-data-3f4625019fd9

ARIMA model: https://app.datacamp.com/learn/courses/arima-models-in-python