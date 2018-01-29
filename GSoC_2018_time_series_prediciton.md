# Time series prediction

Time series problems could be found in various areas of our life:
 * health care: ICU vital signs
 * financial market
 * sensor data

All of them requires a very different way of processing the input data and to train ML models, than in case of 'traditional' data set, even cross-validation is specific for this domain, [see a quick intro](https://robjhyndman.com/hyndsight/tscv/) into this domain.

### Mentors
 * [Viktor](Viktor%20Gal) (github: [vigsterkr](https://github.com/vigsterkr), IRC: wiking)

### Difficulty & Requirements
 * C++ as Shogun needs to be extended quite a lot
 * time series indicators
 * independent

### Description
The application of the project could be from any of your favourite domain, e.g.: 
 * healthcare: ICU data [eICU](http://eicu-crd.mit.edu/about/eicu/), [MIMIC](https://mimic.physionet.org/)
 * finance: [CryptoCurrency History](https://www.kaggle.com/sudalairajkumar/cryptocurrencypricehistory), [BETA-IV](https://www.kaggle.com/c/financial-prediction-using-machine-learning), [S&P 500 Stock Data](https://www.kaggle.com/camnugent/sandp500)

The main contribution of this project would be to develop methods within Shogun to support time series data processing and modelling. As there are already very good libraries that supports some of the required methods for time series analysis (e.g. [Stan](http://mc-stan.org/)) the initial task would be to design how to integrate these tools into Shogun as implement an MVP that exposes the required method into Shogun itself.

### Useful resources
 * [Stan](http://mc-stan.org/)
   * https://github.com/nwfsc-timeseries/atsar
   * http://www.unofficialgoogledatascience.com/2017/07/fitting-bayesian-structural-time-series.html 
   * http://tharte.github.io/mbt/mbt.html
   * https://github.com/michaelweylandt/R-Finance-2016-Tutorial-Materials/raw/master/RFin2016.pdf
   * http://mc-stan.org/users/documentation/tutorials
