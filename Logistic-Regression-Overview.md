# Overview

This wiki page will be detailing important information about logistic regression from several sources. The aim is to identify when to use logistic regression, what are the advantages and disadvantages, and how to interpret the model outputs from logistic regression.

## Background

It is important to note what the goal of using logistic regression is and what the notation looks like. Here we are trying to predict a dichotomous outcome variable (0,1) from a set of predictors. The problem occurs because the values of our predictors are going to vary- as they should, but our outcome does not. So to get around this, logistic regression models the **probability** of an event occurring, specifically outcome = 1 occurring. 

There is a problem, probabilities are restricted from 0 to 1 and just like before, we want our outcome variable to vary more. To get around this, we can use the log of the odds, which is the same as taking the logs of a probability occurring divided by the probability not occurring (odds).

$$\eta = log\frac{p}{1-p} $$

By having the log of the odds, the distribution of the modeled probabilities changes to -$`\infty`$ when *P*=0 and $`\infty`$ when *P*=1. Thus, to further drive the point home, we model the outcome of a dichotomous variable using the logit of the probability of the event occurring. The logit is the natural logarithm of the odds of the event occurring, specifically the event being equal to 1.

$$logit(p_{i}) = log\frac{p_{i}}{1-p_{i}} = \eta_{i} = \beta_{0} + \beta_{1}x_{1i} +...+ \beta_{k}x_{ki}$$

