# Web-Tool for Disease Incidence Estimation with Shogun

Predicting how some diseases spread among the population of certain countries
is a useful application to machine learning techniques to a real-world problem.
Several studies highlighted how it is possible to estimate the incidence of certain
diseases by looking at social networks (e.g. Twitter) and/or other sources of information.

This project means to replicate the work of McIver and Brownstein [1] by using Shogun
and by creating a tool which can be used to monitor influenza-like illnesses in near-real-time.
In the presented paper, the author shows how it is possible to estimate the incidence of
influenza-like illness in the USA by looking at Wikipedia's page views of certain articles.

Several hints suggest that this model can also work for other countries as well.

Ideally, this GSoC project can be divided into two parts:

* Training a model over Wikipedia's data and evaluate the results;
* Expose the model to the internet and expose some REST API to obtain estimates;

The first part is aimed to replicate the results of the original paper by using Shogun architecture.
The output of this first part will be a complete script/notebook which shows the obtained results, a data
analysis/visualization section and a description of the models used with their strength and weaknesses.
Moreover, the first part must also produce a serialized version of the final Shogun model such to be reused
and updated. 

The second part of the project is aimed to expose this model to the internet by an API. The ideal outcome of
this would be a docker container which deploys the model. A web interface must be available such to show the
current ILI estimated levels by fetching data from the Wikipedias API [3]. 

## Mentors

* Giovanni De Toni (github: [geektoni](https://github.com/geektoni))

## Requirements

You need to know:
* C++
* Python
* Shogun (just a little bit)
* Machine Learning Basics (understanding of regression models)
* Docker and Flask (basic level)

## First Steps

 

## Why this is cool

## Useful Resources

- [1] [Wikipedia Usage Estimates Prevalence of Influenza-Like Illness in the United States in Near Real-Time](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1003581)
- [2] [Wikipedia's Pageview + Influenza Incidence in Europe](https://zenodo.org/record/2248501#.XidYnsZKimE)
- [3] [Wikipedia Pageview API](https://wikitech.wikimedia.org/wiki/Analytics/AQS/Pageviews)