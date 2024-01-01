### Hi everyone!
## What is this project?
this project is "Forecasting and checking currency price fluctuations"
This program shows the price of several currencies against the euro in a chart.
And it can also predict price fluctuations in the next 5 days and show it in a chart and in a table.
## How it works?
In this project I used ARIMA machine learning algorithm.
## The ARIMA model...
The Autoregressive Integrated Moving Average (ARIMA) method model predicts the next step in the sequence as a linear function of the differenced observations and residual errors at prior time steps.

The method integrates the principles of Autoregression (AR) and Moving Average (MA) models as well as a differencing pre-processing step of the sequence to make the sequence stationary, called integration (I).

The notation for the model involves specifying the order for the AR(p), I(d), and MA(q) models as parameters to an ARIMA function, e.g. ARIMA(p, d, q). An ARIMA model can also be used to develop AR, MA, and ARMA models.

The ARIMA approach is optimal for single-variable time series that exhibit a trend.

ARIMA model, is one of the m_learning algorithms to predict non_linear data here 
## How i found the best parameters
i spend much time to find the most efficient parameters to each argument the model required, with drop the model
in three "for_loop" to reach to the most suitable set of the parameters for predicting next days. in the case"eurrub" (euro to ruble) it
worked incredibly awesome! *** IT COULD PREDICT NEXT 5 DAYS PRICES FLUCTUATIONS COMPLETELY!***  in other
cases it could predict near days with acceptable values and finally in one case it stuck in one price.

