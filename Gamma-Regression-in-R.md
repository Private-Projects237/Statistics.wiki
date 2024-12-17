# Overview

We will be summarizing information from [Getting Started With Gamma Regression](https://library.virginia.edu/data/articles/getting-started-with-gamma-regression). The goal is to have a deep enough understanding of gamma regression to finish the analysis needed for our master's thesis. 

## Background Review

In stats, we covered in great detail the normal distribution curve. The curve is described by the **parameters** mean and standard deviation. In R, we can create a normal distribution curve and set its parameters by using the `dnorm()` and `plot()` functions
```
x <- seq(from = -1, to = 5, by = .15)
plot(dnorm(x, mean = 2, sd = 1.2))
```
We can think of this distribution that we created as that of the population. We can then use the function `rnorm()`, which we can think about as creating this distribution from above, then then taking x samples to create a mean from those sample means. The idea is that the more samples we have, the more close the calculated mean from the samples will be to the true population mean. 

```
set.seed(99)
y <- rnorm(n = 1000, mean = 2, sd = 1.2)
mean(y)
```

The same is true for calculation the standard deviation of the samples
```
sd(y)
```

### Introduction into Generalized Linear Models

We can now take this information and move to **generalized linear model**. These models build upon the concepts of regular linear regression, but now allow the outcome to use other distributions instead of normal. To use generalized linear models, we need to understand the different types of distributions and what links are. A normal distribution is referred to as guassian, while the link portion indicates if we want the data transformed or not. With this in mind, we can also estimate the mean and standard deviation of a vector by producing an empty model.

```
m1 <- glm(y ~ 1, family = gaussian(link = "identity"))
s1 <- summary(m1)
s1
```
|Empty model Output|
|------------------|
|<img width="487" alt="Screenshot 2024-12-17 at 4 18 24 PM" src="https://github.com/user-attachments/assets/641acfc6-45d7-4430-903f-ddc6473cd3fb" />|

- The intercept `1.97108` is identical to the sample mean of vector `y`
- The dispersion parameter `1.5065` is the 'estimated' variance of the data
- We can take the square root of the dispersion parameter (= 1.22742) and this will produce the standard deviation of vector `y`.


|Equation Notation|
|-----------------|
| <img width="706" alt="Screenshot 2024-12-17 at 4 35 19 PM" src="https://github.com/user-attachments/assets/3efa8e3b-889c-43bd-8b26-127182ba0826" />|

Where
 - $` y_{i}`$ represents each observed value in vector `y`
 - $` \beta_{0}`$ represents the expected value for `y`, in this case its mean of y or `1.97108` 
 - $` \epsilon_{i} `$ represents the difference between the predicted value (y-intercept) and the observed value for *i*
 - $` \sigma^2 `$ represents the variance of the scores and the errors, in this case `1.5065`, which is the dispersion parameter in the model.  

For this particular model, that includes no predictors, we can technically use the errors to obtain the variance and standard deviation of the scores and vice versa. Thus, if we wanted to know the SS, we could calculate them from both scores and the errors. 



