# Overview

This wikipage will be covering information from Chapter 2: Logistic Regression of the Extending the Linear Model With R Textbook.


### Background

Let's say we have an outcome variable that is comprised of 0's and 1's and we would like to build a model from a set of predictors to describe the relationship. We would have to *construct* a linear predictor.

$$\eta_{i} = \beta_{0} + \beta_{1}x_{i1} + ... + \beta_{q}x_{iq} $$

Basically a linear predictor ($`\eta_{i}`$) is just a linear equation comprised of beta estimates and predictor variables. This idea can be 'extended' to models for other types of outcomes, which is the main feature of generalized linear models (GLMs). Okay so now that we understand the linear predictor, we need this to be equal to our outcome variable. Seeing how we have 0's and 1's in our outcome, we would think that we could just get the probability of when an event = 1 as $`\eta_{i}`$. However, we cannot do this because a linear predictor by nature is not bounded- it can take any values from $`-\infty`$ to $`\infty`$. So what we need to do is essentially transform the probabilities so that the predicted values are unbounded! We can do this by taking the log-odds.

$$\eta = log\frac{p}{1-p}$$

and then the inverse of the log-odds (logit):

$$p= \frac{e^{\eta}}{1+e^{\eta}}$$

This transformation to the predicted log-odds of the outcome being equal to 1 is called a **logit link**. We can then take the inverse of the logit to obtain the predicted probabilities. We can use `logit()` and `ilogit()` functions from the 'faraway' package to better understand this. 

```
library(faraway)
curve(ilogit(x), -6, 6, xlab=expression(eta), ylab= "p")
```

This code is basically producing the following:

$$ilogit(x)= \frac{e^x}{1+e^x}$$
 
`x` is not a vector that exists in the global environment. Instead, it is a place holder in which the `curve()` function populates values. We then express the range for the x-axis with the arguments `-6,6`, not providing this will use the default `0,1`, which will only produce part of the graph and not what we want to see. The other parameters are just renaming of the axes.

|Logistic Relationship Between Probability of a Response and the linear predictor eta|
|---|
| <img width="503" alt="Screenshot 2025-01-01 at 3 50 15 PM" src="https://github.com/user-attachments/assets/f0b9ab62-fb61-4ee8-a1d0-3a59c2780955" /> |

This line is essentially what gets created during a logistic regression. So for modeling responses or the outcome, it is not going to be producing 1's and 0's, instead it will be producing probabilities.

### Estimating Parameters in the Model

The model estimates parameters by using **maximum likelihood**. Below we have the log-likelihood using a logit link.

$$l(\beta) = \Sigma_{i=1}^n[y_{i}\eta_{i}-log(1+e_{i}^n)]$$
 
Using this, we can obtain the maximum likelihood estimates $`\hat{\beta}`$and then calculate their standard errors. 

### Running a logistic regression

```

lmod <- glm(chd ~ height + cigs, family = "binomial", wcgs)
summary(lmod)
cbind(LOR = coef(lmod), OR = exp(coef(lmod)), confint(lmod))
```

|Model Output|
|------------|
|  <img width="428" alt="Screenshot 2025-01-01 at 4 07 56 PM" src="https://github.com/user-attachments/assets/83f50f51-ed7c-4155-b9a8-862a4b4c4c1e" /> |
  
We should be very familiar with the output of these models. The model produces beta-estimates as log-odds, which can then be converted into odd ratios by exponentiating them. These coefficients come with z-statistics and their p-values. It is better to just report the confidence intervals of the odd ratios! As long as 1 is not within the range then they are considered significant predictors.



