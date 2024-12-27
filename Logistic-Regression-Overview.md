# Overview

This wiki page will be detailing important information about logistic regression from several sources. The aim is to identify when to use logistic regression, what are the advantages and disadvantages, and how to interpret the model outputs from logistic regression.

## Background

The background was heavily inspired by [Logistic Regression Advanced Statistics Using R](https://advstats.psychstat.org/book/logistic/index.php)

It is important to note what the goal of using logistic regression is and what the notation looks like. Here we are trying to predict a dichotomous outcome variable (0,1) from a set of predictors. The problem occurs because the values of our predictors are going to vary- as they should, but our outcome does not. So to get around this, logistic regression models the **probability** of an event occurring, specifically *p*=1. 

There is another problem, probabilities are restricted from 0 to 1 and just like before, we want our outcome variable to vary more. To get around this, we can use the log of the odds, which is the same as taking the logs of a probability occurring divided by the probability not occurring (odds).

$$\eta = log(\frac{p}{1-p}) $$

By calculating the log of the odds, the distribution of the modeled probabilities changes to -$`\infty`$ when *P*=0 and $`\infty`$ when *P*=1. Thus, to further drive the point home, we model the outcome of a dichotomous variable using the logit of the probability of the event occurring. The logit is the natural logarithm of the odds of the event occurring, specifically the event being equal to 1.

$$logit(p_{i}) = log(\frac{p_{i}}{1-p_{i}}) = \eta_{i} = \beta_{0} + \beta_{1}x_{1i} +...+ \beta_{k}x_{ki}$$

## Interpreting the Results

Let's say we run an empty logistic regression model, the y-intercept for that model will be the log odds of the probability of the outcome equaling 1. In other words, if you obtain the number of times the event is equal to 1 in the raw data and divide it by the total number of observations, that value will be equal to the y intercept (log odds of the event = 1) when converted back into a probability (`plogis()`).

$$\beta_{0} = log(\frac{p}{1-p})$$

Now let's say you run a logistic regression with a predictor. The y-intercept will no longer represent the log odds of the probability of the event = 1 in the data, instead, the y-intercept will express some probability of the event when the included predictor into the model is at 0! What becomes meaningful now is the interpretation of the beta coefficients. These beta estimates represent the **difference in log odds when a predictor changes by 1 unit**. Meaning that these beta estimates are always giving you information about a comparison, **not** to the y-intercept like in regression with factors, but more like a difference when looking at the effect of a continuous variable. For example, if a predictor is treatment group (0, 1), then the beta estimate will represent the log odds of the treatment (treatment is equal to 1) influencing the probability of the outcome event being equal to 1. Thus, taking the exponential `exp()` of this estimate will convert it into an `odds ratio`, which is what gets interpreted- with a value greater than 1 meaning it increases the probability of the outcome being equal to 1, a value smaller than 1 decreases the probability of the outcome being equal to 1, and a value near 1 indicates there is not much of a difference in the effect of the group on the probability of the outcome being equal to 1. 

We notate this as well with the following two expressions, both sides of the same coin.

- When the predictor $`x_{1}`$ is equal to 1

$$log(\frac{p}{1-p})|(x_{1}=1) = \beta_{0} + \beta_{1}$$

- When the predictor $`x_{1}`$ is equal to 0

$$log(\frac{p}{1-p})|(x_{1}=0) = \beta_{0} + \beta_{1}$$

- The beta estimate for this predictor $`x_{1}`$ is expressed as a difference between its two levels. 

$$log(\frac{p}{1-p})|(x_{1}=1)-log(\frac{p}{1-p})|(x_{1}=0)$$

- When subtracting log odds, we can essentially rewrite the expression as division, due to the rules at this unit scale. The expression below is pretty ugly but essentially it is the odds of $`x_{1}=1`$ divided by the odds of $`x_{1}=0`$ inside of the natural log. Also do not get it confused, these values of 0's and 1's represent the values of the predictor not the outcome!

$$log(\frac{\frac{p(x_{i}=1)}{1-p(x_{i}=1)}}{\frac{p(x_{i}=0)}{1-p(x_{i}=0)}}) = \beta_{1}$$

- Thus, really the next step is to remove the natural log portion of the equation above, we can do that by using the `exp()` function. This leaves us with the following:

$$\frac{ODDS(x_{1}=1)}{ODDS(x_{1}=0)} = exp(\beta_{1})$$

- As mentioned, the exponential of the beta estimates (not including the y-intercept) will represent an odds ratio, which is what gets interpreted from the model. This value when greater than 1 can be interpreted as times. Thus, if a beta estimate produces an odds ratio of 2, then that means when the **predictor is equal to 1** that the odds of the outcome being equal to 1 is two times the odds of the outcome being equal to 0.

- The odds ratio can also be explained by percentages instead of times (notice the explanation will always state odds not matter what). Take the calculated odds ratio and subtract it by 1. The value that remains is the percentage of increase in the odds of the outcome being equal to 1 than the outcome being equal to 0 when the predictor is equal to 1. 

- Now, if the odds ratio calculated from the beta estimate is less than 1, then we can use the method from above to better explain its effect. Take that value and subtract it by 1 and then change its sign to positive. That value will now represent the percentage decrease in the odds of the outcome being equal to 1 compared to the outcome being equal to 0 when the predictor is equal to 1.

## Standard Errors and Confidence Intervals
 
We producing a beta estimate, the test for inferential statistics is going to be a z-test, not a t-test. Additionally, some statistical programs will produce a Wald statistics. The Wald statistic is just the square of the z-test, therefore, they are both providing the same information. Obviously if the p-value corresponding with the z-test is smaller than the alpha threshold then that would be considered a significant predictor. 

Additionally, it is common to report not the standard errors of the log odds (which gets converted into an odds ratio) but the confidence intervals! To obtain the confidence intervals, we can use the `confint()` function. Now you have to be cautious! If you simply use the `confint()` function on your model, you will obtain the confidence intervals of the log odds. We do not want to report that (unless you will be reporting your findings in the log odds scale), instead, you will want to exponentiate these values- so it is advised to use `exp(confint(model))`. If the values within the range of your confidence interval DO NOT CROSS the value 1, then that means that predictor is significant. 

## Overall Model Fit

In a multiple regression, our interest is to assess model fit by seeing how much of the variance in the outcome is explained by the introduction of predictors. For logistic regression, we cannot calculate this variance- instead we are focused on **deviance**! An empty model is used to describe how much deviance is present when the overall mean probability is used as a predictor. When we add predictors to the model, we expect the deviance to decrease. If the deviance is statistically significant from that of the empty model, then we will know the predictors in that model as significant and overall useful. Additionally, it is important to note that the difference in the deviance follows as **chi-square distribution**. Essentially we can test this in model comparison using the `anova()` function. 

# Example 1: 

The following information is following the example from [Logistic Regression Advanced Statistics Using R](https://advstats.psychstat.org/book/logistic/index.php), where we will be predicting compliance with mammography screening recommendations (1: yes; 2: No).

This dataset requires no cleaning, which is nice so we can get directly to the point.

```
# Load in data
mamm <- read.csv("https://advstats.psychstat.org/data/mamm.csv")
```

|Descriptive of the Dataset|
|--------------------------|
|<img width="383" alt="Screenshot 2024-12-27 at 3 34 42 AM" src="https://github.com/user-attachments/assets/e659298b-0cc0-4854-bd57-e1c2a761d5d2" />|

Where:
 - y: compliance with mammography screening recommendations (1; 0)
 - x1: whether she physician recommendation for screener (1; 0)
 - x2: current patient knowledge of screening and breast cancer (.11-.89)
 - x3: patient perception of screening benefits (0; 1; 2; 3; 4; 5)
 - x4: patient perception of barriers/issues with being screened (0; 1; 2; 3; 4; 5)

Now we can run a model with all of the predictors in it. To run a logistic regression, we neeed to use the generalized linear model function `glm()` and we need to specify the family `family = binomial` and the link function `(link='logit')`. The family parameter indicates what distribution to be used for the outcome- for logistic regression we will be using 
```
m1<-glm(y~x1+x2+x3+x4, family=binomial(link='logit'), data=mamm)
summary(m1)
```
| Model Output |
|--------------|
|<img width="527" alt="Screenshot 2024-12-27 at 3 39 29 AM" src="https://github.com/user-attachments/assets/1c8eec63-bf3c-44cd-8d18-35988c861b69" />|

As we should know from the background section, the estimates provided are all log odds, to make sense of these values we will need to exponentiate them using `exp()`.

|Model Odds Ratios/Odds Percentages|
|-----------------|
| <img width="441" alt="Screenshot 2024-12-27 at 3 49 52 AM" src="https://github.com/user-attachments/assets/6f0e7453-9ee6-45de-be0f-a428ed6a7919" /> |

Now there are two approached to interpreting the results, by keeping them in their original exponentiated format and reporting the values as times of odds or we can subtract them by one, changing the interpretation to percentage change in the odds. 
- 'For x1, if a woman receives a screening recommendation, the odds for her to be in compliance with screening is about 5.9 times of the odds of a woman who does not receive a recommendation given x2, x3, and x4 are the same.'
- 'For x2, if a woman has one unit more knowledge on breast cancer and mammography screening, the odds for her to be in compliance with screening decreases 58.1% (.419-1 = -58.1%, negative number means decrease), keeping other variables constant.'
- 'For x3, if a woman's perception about the benefit increases one unit, the odds for her to be in compliance with screening increases 81% (1.81-1= 81%, positive number means increase), keeping other variables constant.'
- 'For x4, if a woman's perception about the barriers increases one unit, the odds for her to be in compliance with screening decreases 14.2% (.858-1 = -14.2%, negative number means decrease), keeping other variables constant.'

|Exponentiated Confidence Intervals| P-values in the Summary Output |
|----------------------------------|--------------------------------|
|<img width="293" alt="Screenshot 2024-12-27 at 4 03 54 AM" src="https://github.com/user-attachments/assets/b35913f0-efd4-4953-a910-90f66de2c32c" />| <img width="465" alt="Screenshot 2024-12-27 at 4 06 32 AM" src="https://github.com/user-attachments/assets/edd9017d-eea4-4ff6-bbed-75fb7c6de11e" />v|

The p-values from the `summary()` function and the exponentiated confidence intervals of the log-odds mention the same information- that x1 and x3 are significant predictors while x2 and x4 are not. 

# Example 2: