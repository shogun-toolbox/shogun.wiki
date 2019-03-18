# Time traveling with Shogun

This project is to design an API for solving time series related Machine Learning problems, and to write a reference implementation covering a few selected algorithms.

### Mentors
 * [Heiko](Heiko%20Strathmann) (github: [karlnapf](https://github.com/karlnapf), IRC: HeikoS)
 * [Markus](https://www.turing.ac.uk/people/doctoral-students/markus-loning) (github: [mloning](https://github.com/mloning))

### Difficulty & Requirements
Medium. 

You need know
 * What time series are
 * Some basic algorithms that work on time series
 * Have some basic understanding of how major ML libs deal with time series (e.g. Pandas)
 * Know a thing or two about object oriented API design
 * Understand how the (new) Shogun API works (see meta examples)

### First steps
The very first step is to understand that we first and foremost want to develop an *API* for time series problems.
Rather than directly start implementing algorithms, it is most crucial to first have a couple of iterations on deciding the following questions:

* How do other ML libs deal with time series. We need to document and compare, then pick the best approaches.
* What are the use-cases we want to serve with this project. Write down pseudo code for time series applications that users might have. This requires some creativity or web-search to find a problem. Then imagine you already built the framework -- what would the user interface look like? It would be best to write down such use-cases for multiple algorithm classes (classification, prediction, smoothing, etc)
* What base classes have to be added for data representation, transformations, and algorithms. A class diagram would be useful here
* What are the most basic time series algorithms that you would like to add (Kalman filters for sure, what else?).

### Details
* Design/implementation of unified interface for time-series/panel data related supervised learning tasks/algorithms, this may involve the design of a `task` object which encapsulates instructions on how to derive the target/label to be predicted from the time series data for forecasting tasks;
* Design/implementation of specialised data container for the purpose of handling time series (extending existing ones) in a supervised learning context with separated meta-data, e.g. whether instances have series with equal or unequal length, and efficient methods for indexing/slicing/applying functions in time dimension;  
* Implementation of algorithms for simple classical time-series forecasting (e.g. ARIMA), supervised/panel forecasting and time-series classification/regression;
* Design/implementation of reduction strategies where time-series/panel data related prediction tasks are reduced to tasks that can be solved with classical supervised learning algorithms by re-arranging/transforming the data into the required tabular format.
* Design/implementation of meta-estimators for tuning estimators in a forecasting setting. 
### Optional
TBC

### Is this project for you?
You like designing nice APIs for ML problems? You enjoy implementing fundamental algorithms and showcase how those are used? You are not afraid of writing some C++? You don't mind writing documentation? Then this project is for you!

### Why this is cool
There are very few principles time-series libraries out there, so you would be working on something that could be potentially very useful for a large number of people :)

### Useful resources
 