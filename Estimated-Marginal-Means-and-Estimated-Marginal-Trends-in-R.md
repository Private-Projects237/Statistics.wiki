# Overview

Here we will be giving an overview of estimated marginal means and how to calculate them in R. Most of the information uses examples from [Getting started with emmeans](https://aosmith.rbind.io/2019/03/25/getting-started-with-emmeans/). Additionally, review on the `emmeans()` function in R is available at [rvlenth/emmeans](https://github.com/rvlenth/emmeans)

### Background

According to ChatGPT, estimated marginal means represent an average response (mean) of a dependent variable at a certain level of a predictor while accounting for the other covariates in the model, or holding them constant. Thus, estimate marginal means are the expected value of Y in models that have more than one predictor:

$$\hat{Y}_{marginal} = \beta_{0} + \beta_{1}X_{1} + \beta_{2}X_{2} + ... + \beta_{k}X_{k}$$

Where:
- $`\hat{Y}_{marginal}`$ is the estimated marginal mean for a certain level of the factor or covariate of interest
- $`\beta_{0}`$ is the intercept, and $`\beta_{1}, \beta_{2},..., \beta_{k}`$ are the coefficients of the model.
- $`X_{1}, X_{2},...,X_{k}`$ are the values of the other covariates that are held in the calculation. 

Essentially, `emmeans()` provides the mean outcome for each factor level, after adjusting for the other variables in the model. 

Additionally, there is another function named `emtrends` to be familiar with. While `emmeans()` is calculated the estimated group mean of levels in a factor, `emtrends` is calculating estimated slopes or rate of change!  





