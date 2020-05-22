
***
# Support and Resistance
To generate the support and resistance lines, we choose the top 3 local minima and maxima of the BTC price graph displayed and generate the line of best fit through these points. 

# Moving Averages
Graphing the moving average of the price of BTC helps to filter out short-term fluctuations in price and provides a more general graphical depiction of the trends. The moving average can be used as an indicator. 

## Simple moving average (SMA)
A simple moving average is calculated by taking the mean price over a set period of time. 

## Exponential Moving Average (EMA)
An exponential moving average is similar to the simple moving average, except that more recent points are given a heavier weight in order to make the analysis more relevant to recent market fluctuations. Here, we used a factor of K = 2/(n+1) to calculate the EMA for various periods of time. 

# Moving Average Convergence Divergence (MACD)
The MACD is another indicator that incorporates two moving averages of a price. The MACD is usually calculated using the following equation:

12-period EMA - 26-period EMA

# Bollinger Bands
Bollinger Bands consist of an upper and a lower band that are used to generate overbought or oversold signals based on a 20-day simple moving average (EMA). The two bands (upper and lower) are calculated by finding the value which is 2 standard deviations above and below the MA line. 

According to Investopedia, this is a typical Bollinger Band calculation method:

BOLU=MA(TP,*n*)+*m*∗*σ*[TP,*n*]

BOLD=MA(TP,*n*)−*m*∗*σ*[TP,*n*]

**where:**

BOLU=Upper Bollinger Band

BOLD=Lower Bollinger Band

MA=Moving average

TP (typical price)=(High+Low+Close)÷3

*n*=Number of days in smoothing period (typically 20)

*m*=Number of standard deviations (typically 2)

*σ*[TP,*n*]=Standard Deviation over last n periods of TP

It is thought that when prices move closer to the upper band, the the market is more overbought, and when prices move to closer to the lower band, the the market is more oversold. Since standard deviation from the MA is a measure of volatility in this case, constricting bands are a sign of reduced volatility while expanding bands are a sign of increased volatility. 

However, a limitation of Bollinger Band analysis used in this way is that data from all 20 days is weighted equally, but data from 20 days ago may not be as relevant to data from yesterday is. 
​	
# Oscillators

## Relative Strength Index (RSI)

## Stochastic Oscillator

## Rate of Change (ROC)

## Money Flow Index (MFI)