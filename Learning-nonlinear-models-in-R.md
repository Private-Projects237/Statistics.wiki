# Overview
This wikipage will be covering the three videos referenced in the [nlraa github](https://github.com/femiguez/nlraa) that discuss nonlinear regression models. We will be covering the models used, their pros and cons, how to specify the models in R, and how to interpret them. Specifically there are the videos that we will be referencing to:
- [Why use nonlinear models?](https://www.youtube.com/watch?v=fIQV4JxXnnA)
- [Why use nonlinear (mixed) models?](https://www.youtube.com/watch?v=6ujBQxKYlwY)
- [Nonlinear models (part III)](https://www.youtube.com/watch?v=cDm9UhwGSXo)


# Video 1: Why use nonlinear models?

### What do I mean by nonlinear models?
- This means that you are looking at some relationship between x and y and that relation is not linear. Even if there are several covariates in your model, that the main relationship you care about is non-linear.
- As we see in 'Example 2', on the graph to the left, we can have models with some **break point**, this we can see in biology or ecology where the relationship is a certain way but after some point that relationship changes. 

| Example 1 | Example 2 |
|-----------|-----------|
| <img width="400" height="300" alt="Screenshot 2025-09-18 at 2 55 47 PM" src="https://github.com/user-attachments/assets/9a18a738-6675-4e9f-84ed-27334e26aee4" /> | <img width="400" height="300" alt="Screenshot 2025-09-18 at 2 56 13 PM" src="https://github.com/user-attachments/assets/4889c59e-8114-412f-93fd-6fb8f68d4de2" /> |  


### What options do we have?
- This is example of the oranges tree dataset. It is common in the plan literature to record the size (circumference) of plants over time. So below we have age on the x-axis and circumference on the y-axis. Below, if we try to automate the the fitting of the points we would get a simple linear relationship, but we know it is more of an s shape. 

| Tree circumference as a function of age (nonlinear) |
|-----------------------------------------------------|
| <img width="400" height="300" alt="Screenshot 2025-09-18 at 2 59 51 PM" src="https://github.com/user-attachments/assets/61bf5cc7-dca1-40d1-8175-3a710a678097" /> |

#### Polynomials

- An **option** of model to fit this type of relationship is **polynomials**. 
- Interestingly, polynomials fit into the description of traditional linear models. Like if you were to fit a linear model using matrix algebra, you would have some matrix Y and that is equal to a matrix X that is post multiplied to a vector of beta estimates plus the error. The distribution of the errors is assumed to be normally distributed with a mean of 0 and a variance of sigma squared. So we see here the similarity between polynomial models and regular linear models, they are I think specified the same? 
- Something important to note, sometimes when researchers look at their residuals, they notice that they do not seem to look normal, so they try to then do some transformation on the response to address this, however, in reality what can address this sometime is being aware that the fitted linear relationship should have actually been nonlinear. So this means that if a nonlinear model is fit to the data correctly, then the residuals (when plotted) should look normal.
- Also, transformations are generally **not recommended**. Sometimes this is the right choice but it requires careful consideration. 
- Today there are better alternatives to this.
- Okay so below we have the same data tree example instead this time we fit a sixth degree polynomial. We see that this model is not performing very well **outside** the data. Also the line is wiggly which is not very good. 
- Basically, huge no no to base your prediction on a polynomial.

| Fitting the tree circumference by age data with a sixth polynomial model | Problems with predicting using a polynomial |
|--------------------------------------------------------------------------|---------------------------------------------|
| <img width="400" height="300" alt="Screenshot 2025-09-18 at 3 07 37 PM" src="https://github.com/user-attachments/assets/3dcee29a-89a4-4b90-8d2c-7ea2721abae0" /> | <img width="400" height="300" alt="Screenshot 2025-09-18 at 3 09 33 PM" src="https://github.com/user-attachments/assets/dbcf7656-6746-4b17-9d8f-8bc5561c918a" /> |

 - **Advantages**:
    - Are still linear models
    - Easy to fit
    - Easy to "understand" mathematically

 - **disadvantages**:
    - Interpolating (not good); wiggly lines
    - Extrapolating (bad)
    - Interpretation (difficult)
    - Unstable parameters
    - Questionable predictive ability

#### "Classical" nonlinear models

- Now we will move to discuss "classical" nonlinear models
- Now the relationship between the outcome and the predictors are not done in a linear way. The equation for this looks like:
    - $`y = f(x,\beta) + \epsilon`$
    - $`\epsilon \sim N(0,\sigma^2)`$
- We still assume the errors are normally distributed with a variance.
- Below we have an example of a traditional classic nonlinear model (logistic growth function)
- Where A is some asymptote and the X is our predictor (Age) and Xm is the inflection point. The s is called the scale. 
- So below is the logistic growth function shows an 's' shape type of pattern, and different asymptotes are going to cause a greater or lower biomass or growth of that plant, animal, subject (plot to the left). Different inflection values are going to move the line forward or backward. The scale controlled how spread out it is or the pattern that is forming (like narrow vs wide s).

| Asymptote Effect | Inflection Point Effect | Scale Effect |
|------------------|-------------------------|--------------|
| <img width="351" height="351" alt="Screenshot 2025-09-18 at 3 44 42 PM" src="https://github.com/user-attachments/assets/a0714208-ac80-4a60-a30c-24208df08557" /> |<img width="351" height="351" alt="Screenshot 2025-09-18 at 3 44 59 PM" src="https://github.com/user-attachments/assets/41c03b56-1487-4301-b57e-9a5f02025fdb" /> | <img width="416" height="403" alt="Screenshot 2025-09-18 at 3 45 19 PM" src="https://github.com/user-attachments/assets/5fbb4124-2831-4f6d-996d-f44b3b94adc9" /> |

- So when it comes to using the "classical" nonlinear model here are some advantages and disadvantages

 - **Advantages**:
    - Theoretical derivation (some)
    - Parsimony (few parameters)
    - Parameters have a direct interpretation
    - Compared to polynomials the are:
    - interpolation (good)
    - extrapolation (better)
    - stable parameters

 - **disadvantages**:
    - No analytical solution (need starting values)
    - Harder to fit "complex" nonlinear models
    - Which model to choose? (need a lot of subject matter to pick among competing models)

- For "classical" nonlinear models (in R):
- Starting values are tricky (it's an "art")
- Because of this reason, in the 'stats' package, there are functions, some self start functions that start with SS, and you can use them for different types of models. They provide starting values in an automatic way and derivatives. 
- Below are examples of when you would use a nonlinear model. This is a nonlinear model that has a breakpoint, and it can be handled by nonlinear models. 

| Nonlinear model: Linear-plateau |
|---------------------------------|
| <img width="400" height="300" alt="Screenshot 2025-09-18 at 3 55 37 PM" src="https://github.com/user-attachments/assets/09d50dc8-2c45-4ac1-97b3-e0fac417c4a4" /> |

- Now we talk about **beta growth functions**. The takeaway here is that this type of model is pretty tricky to correctly specify because there are several parameters and they need to be transformed into several ratios and do all this tricky math and a mistep will result in the wrong result. 
- But they can be very good, like at capturing relationships where there is a negative curve, like a negative parabola but that only occurs within some interval of x like in the example below. Below we fit three parameters, and it has some nice characteristics. This plot is related to herbacide, as in giving more you get less growth and vice versa. 

| Beta growth function example |
|------------------------------|
| <img width="535" height="390" alt="Screenshot 2025-09-18 at 3 59 53 PM" src="https://github.com/user-attachments/assets/098c6e6d-337f-49b9-bc8c-c2e66fafec60" /> |

- Another example is shown that is modeled with Gardner's function. I skipped it because who cares tbh. Anyway all of these examples relate back to "classical" nonlinear models. 
- Now let's go back to our orange trees data. The r code to do this is down below plus the code to fit the polynomial so you can compare. 
- The nice thing about the 'SS' function is that it makes specifying the nonlinear model easy. We don't need to worry about starting values or derivatives, this is done automatically. 

```
# Fitting a sixth degree polynomial model
fit.poly <- lm(circumference ~ poly(age, 6), data = Orange)

# Fitting a logistic growth model
fit.nl <- nls(circumference ~ SSlogis(age, Asym, xmid, scal),
              data = Orange)
```

| Logistic Function Fitted to Orange Trees | Model Summary Output |
|------------------------------------------|----------------------|
| <img width="584" height="457" alt="Screenshot 2025-09-18 at 4 18 29 PM" src="https://github.com/user-attachments/assets/abc573c6-162e-4075-a6a1-42b5febe85fa" /> | <img width="505" height="276" alt="Screenshot 2025-09-18 at 4 27 00 PM" src="https://github.com/user-attachments/assets/308aefd6-1012-4e01-a120-df8e7c18e858" /> |

- When we look at the model summary, we see the estimates for our parameters. There are three of them that have interpretation. The asymptote is 192.7 cm, at which we think that those orange trees reach their asymptote growth, the xmid point is the number of days when half of that maximum growth is obtained and the scal can be interpreted as the number of days between when the xmid happens and when we receive about 75% of the maximum growth. 
- Because the starting values are so good, the number of iterations to converge was 0. 

#### nlraa R Package

- This stands for nonlinear regression for agricultural applications. This package provides an additional 21 self starting functions. The benefit is that if I am working with a new dataset, if I want to try 5 nonlinear relationships, that is a lot of work to do from scratch, but having these functions reduces the time to basically seconds. Also this prevents mistakes! All of these provide derivatives and starting values. 

### How can we extend nonlinear model?

- Nonlinear equation we used above to model the orange tree dataset
    - $`y = f(x,\beta) + \epsilon`$
    - $`\epsilon \sim N(0,\sigma^2)`$
- So the orange tree dataset, you might have noticed that with the linear model we assumed constant variance, however, we see in the graph we see that with age the variance increases, so we need a model that accounts for that.
- So we can extend the model is to basically say, as our x increases (notice $`i`$ was added in the subscript) that we will need a different variance (notice $`i`$ was added as a subscript for $`\sigma^2`$)
    - $`y = f(x_i,\beta) + \epsilon`$
    - $`\epsilon \sim N(0,\sigma^2_i)`$
- One way of fitting this type of model to account for changes in variance across the predictor is to use `gnls()`. This is the function used to run nonlinear models using generalized least squares , which is within the 'nlme' package. 

```
# Fitting a model that accounts for changes in variance with x
library(nlme)
fit.gnls <- gnls(circumference ~ SSlogis(age, Asym, xmid, scal),
                 data = Orange, weights = varFixed(~age))
```

- When we fit the model above, we see that the errors do improve a bit- not perfect but it is better. 
- We can also use model comparison with the `anova()` function and see that overall it produces better model fit by comparing AIC, BIC and loglik. 

| Errors of `nls()`| Errors of `gnls()` |
|------------------|--------------------|
| <img width="423" height="350" alt="Screenshot 2025-09-18 at 4 53 46 PM" src="https://github.com/user-attachments/assets/edd4138c-8118-4e17-b4bb-4b85e801253a" /> | <img width="423" height="350" alt="Screenshot 2025-09-18 at 4 55 41 PM" src="https://github.com/user-attachments/assets/874465f0-a104-4a5e-ac47-1a2704350da4" /> |

### How can we assess uncertainty?

- One option is called using **bootstrap**. Here we can **resample data** similar to the data you have collected and refit the model every time you resample it. So here we have done this 1000 times, resample using bootstrap of the model that accounts for increase in variance. Then from those 1000 sampling events, I plotted the 5% quantile, the 50% quantile and 95% quantile of that relationship, and we see that we get an increasing amount of uncertainty around the mean relationship between x and y. 
- So bootstrapping is now something easy we can do for nonlinear models and it is provided in the 'nlraa' package, but you do have to create a function describing what feature of the model you are interested in. We use the `predict()` function where 'x' is the nonliear model we are fitting and then we create a new dataset that goes from 100 to 1600 to make it a smooth prediction, we use system time to time it. Then we use the `boot_nlme()` function where we specify the number of resampling we want to do (1000 = 1e3), we can also specify we want to use parallel processing to speed it up.
- It seems that bootstrapping is important because it allows you to plot 95% confidence intervals with these functions which base R does not allow you to do, so this is important to note for that aspect. 

```
#### Option 1: bootstrapping
library(nlraa)
library(ggplot2)
prd_fun <- function(x) predict(x, newdata = data.frame(age = 100:1600))
system.time(fit.gnls.bt <- boot_nlme(fit.gnls, prd_fun, R = 1e3))

# Extract quantiles, ignoring NA/NaN
quantiles <- apply(fit.gnls.bt$t, 2, quantile, probs = c(0.05, 0.50, 0.95), na.rm = TRUE)

# Create data frame for plotting
plot_data <- data.frame(
  age = 100:1600,
  lower = quantiles[1, ],   # 5% quantile
  median = quantiles[2, ],  # 50% quantile (median)
  upper = quantiles[3, ]    # 95% quantile
)

# Plot using ggplot2
ggplot(plot_data, aes(x = age, y = median)) +
  geom_line(color = "black", size = 1) +
  geom_ribbon(aes(ymin = lower, ymax = upper), alpha = 0.2, fill = "blue") +
  labs(y = "circumference") +
  geom_point(data = Orange, aes(x = age, y = circumference), alpha = .7)
```

| Nonlinear Model Using Bootstrapping to Plot 95% CI across Age |
|---------------------------------------------------------------|
| <img width="602" height="475" alt="Screenshot 2025-09-18 at 5 31 21 PM" src="https://github.com/user-attachments/assets/a0d6d4f1-9c31-4a7a-aa71-c83d7aea2736" /> |

#### Option 2: NL Quantile Regression

- Honestly idk, I should rewatch it but I don't want to. Has something to do with caring more about the distribution of something at different levels of the predictor rather than the mean. 



