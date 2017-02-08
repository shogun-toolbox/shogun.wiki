# Example Data Project - Elections

The idea of the data project is to use ML in general - and of course Shogun in particular - on “real world” data and demonstrate that it its useful beyond the recognising handwritten digits or iris species. 

## Mentors
 * [Heiko](Heiko%20Strathmann) (github: [karlnapf](https://github.com/karlnapf), IRC: HeikoS)
 * [Viktor](Viktor%20Gal) (github: [vigsterkr](https://github.com/vigsterkr), IRC: wiking)
 * [Lea](Lea%20Goetz) (github: [lgoetz](https://github.com/lgoetz), IRC: leagoetz)

### Description

2016 saw some spectacular popular votes, such as the UK “Brexit” referendum and the US presidential elections. Importantly, the outcomes of these votes were deemed surprising. For example, in the election of Donald Trump as 45th president of the United States major news coverage - up until very late during election night - predicted a win for Hillary Clinton (see below). Why should it be so difficult to predict understand and predict voters’s behaviour - even if there are only 2 options - when on the other hand whole personalities can be reconstructed from someone’s facebook preferences? 
Europe has a year of crucial elections ahead of itself, for example France presidential elections, Germany parliamentary elections. The challenge of this GSoC Data Project will be to use Shogun tools in addition to classical data analysis of voter characteristics and understand the election results. Depending on your interest, we can put the focus on mapping voter characteristics or predicting/explaining election outcomes (see for example the Digital Times analysis of the UK 2015 elections which explains their method and even provides code). 

### Waypoints and initial work
* Identify datasets on voter demographics, such as census data, GIP, education levels, as well as surveys on voting intentions for both previous elections most current data
* Clean data and map voter features
* Find predictors for voting behaviour in each constituency
* Use e.g. [Shogun's Decision Trees](http://www.shogun-toolbox.org/static/notebook/current/DecisionTrees.html) to learn predictors
* Predict an upcoming election/ explain a previous election
* Visualize the process and results

### Why this is cool
With a real world data project we can - finally - use the power of Shogun on data that really matter. In particular, understanding voter behaviour and predicting election outcomes is not just (one) holy grail of predicition; the actual events have a huge impact on a lot of people's lifes. So making the right prediction or providing a good explanation for the result really matters!

### Useful resources
* Predicted wins for Clinton from [CNN](http://money.cnn.com/2016/11/01/news/economy/hillary-clinton-win-forecast-moodys-analytics/) and [FiveThirtyEight](https://projects.fivethirtyeight.com/2016-election-forecast/)
* Digital Times [Analysis of UK 2015 elections](https://medium.com/digital-times/the-election-explained-by-the-times-data-team-482d3ab95f5c#.b23thjo7e) with [their code](https://github.com/times/data)
* UK 2015 [Results Analysis](http://extras.thetimes.co.uk/web/public/2015/electionresults2015/index.html#/)
* Voting behaviour [predictors decision tree](http://www.nytimes.com/imagepages/2008/04/16/us/20080416_OBAMA_GRAPHIC.html)
* [Decision trees in Shogun](http://www.shogun-toolbox.org/static/notebook/current/DecisionTrees.html)
