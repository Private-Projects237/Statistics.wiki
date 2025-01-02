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

We can also change the interpretation of the beta estimates by multiplying them by a specific value of interest. For example, instead of explaining that the odds of heart disease are increased by 2.3% for each cigarette smoked in a day, we could instead calculate the increased probability in the odds for a packet of cigarettes smoked (20).

```
exp(beta[3]*20) # 1.5881
```

This means that smoking a packet of cigarettes a day increases the odds of a heart attack by 59%!

We can also calculate **relative risk** but I do not feel like covering it.

### Plotting Predicted Probabilities

It seems there are just many ways to go about doing this. Sticking with the material that we have learned so far- we covered that the logistic regression uses a logit link function and maximum likelihood to produce beta estimates in the log-odds scale. Well the math for predicting probabilities based on the values of the predictors is done in the log-odds scale. Thus, we can choose what values of x we want to predict y and then plot that. 

One way is to extract the beta estimates and then add values we want to see plotted, followed by taking the exponential of these produced log-odds to see them as probabilities. Additionally, notice that we can also take a quick approach using the `plot_model` function we are familiar with- both approaches produce the same plots!

```
plot(jitter(y,0.1) ~ jitter(height), wcgs, xlab="Height", ylab="Heart Disease", pch=".")
curve(ilogit(beta[1] + beta[2]*x + beta[3]*0),add=TRUE)
curve(ilogit(beta[1] + beta[2]*x + beta[3]*20),add=TRUE,lty=2)

library(sjPlot)
plot_model(lmod, type= "pred", terms = c("height", "cigs [0,20]"), axis.lim = c(0,1), show.data = T) +
  labs(y = "Prob(heart disease)") +
  theme_classic()
```

|Probability of Heart Disease by Height (no smoker vs smoker)| Same plot with `plot_model()` function|
|-----|-----|
| ![Screenshot 2025-01-01 at 4 43 41 PM](https://github.com/user-attachments/assets/e70b4056-c825-40bc-8c1c-3b9f3afed405) | ![Screenshot 2025-01-01 at 4 44 15 PM](https://github.com/user-attachments/assets/5d551d7e-545f-46b7-920f-9daa804d5973) |

- It looks like as height increases the probability of heart disease also increases (be mindful this was not significant in the model). Also notice that smokers (dashed line) have a higher probability of heart disease than non smokers (black line).

We can now create another plot of the predicted probability of heart disease across cigarette use. Again we can do this by using the beta estimates from our model or go the easy route and use `plot_model()`


| Probability of Heart Disease by Cigarette Usage (short vs tall)| Same plot with `plot_model()` function|
|-------|-------| 
|![Screenshot 2025-01-01 at 4 47 45 PM](https://github.com/user-attachments/assets/8ef54eb1-762c-4b0f-a39a-81a20c86e38d) | ![Screenshot 2025-01-01 at 4 48 43 PM](https://github.com/user-attachments/assets/bce2a68c-9aea-454b-8b37-3c4e62527f3c) |

### Diagnostics

