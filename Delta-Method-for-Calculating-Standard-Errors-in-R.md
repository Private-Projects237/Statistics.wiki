# Overview
The goal of this wikipage is to cover what the **delta method** is, when to use it, how does it work, and how to calculate it by hand or by using the `deltamethod()` function from 'msm' package. We will be using the following four guides to do this, thus we can have certainty in the results here to be accurate rather than me speculating. These guides are:

1. [Delta Method in R](https://lancebachmeier.com/computing/delta-method.html)
2. [How Can I Estimate The Standard Error of Transformed Regression Parameters In R Using The Delta Method? | R FAQ](https://stats.oarc.ucla.edu/r/faq/how-can-i-estimate-the-standard-error-of-transformed-regression-parameters-in-r-using-the-delta-method/)
3. [What is the Delta Method?](https://cran.r-project.org/web/packages/modmarg/vignettes/delta-method.html)
4. [The delta method and its implementation in R](https://www.r-bloggers.com/2019/03/the-delta-method-and-its-implementation-in-r/)

# Part 1: Delta Method in R
- In this following example we will be generating dummy data (three variables) and then fitting a multiple regression with two continuous predictors. The output of the model will show three parameter estimates, one for the y-intercept and a slope for each of the predictors. Something interesting that we could test is whether the product of the two estimates is meaningful. Algebraically, we can take the slopes and multiply them, however the same cannot be done for their standard errors. Thus, we would have a product of the two estimates without knowing what its standard error would be, which is a problem!
- An approach to get those standard errors is to use the **delta method**. This is pretty complex, and it is not really talked about in terms of what is going on mathematically in the guide, but essentially we can use the information from the slopes and the variance-covariance matrix of the model to produce the standard errors for this product or for any other transformation that we want.
- Additionally, we can create lists which then produces several standard errors for different estimate transformations, or we can code for them one by one, the code below will be showing all of this and it will be relatively short since the guide is short.

### Creating a dummy dataset and fitting a multiple regression with `lm()`

```
# Set seed
set.seed(100)

# Create a dataset
y <- rnorm(100)
x <- rnorm(100)
z <- rnorm(100)

# Fit a model
fit <- lm(y ~ x+z)
```

- The model output is present below. Notice none of the slopes are significant since the code for variables generated them randomly without any being dependent on the other. If we want to know what the product of 'x' and 'z' is we can multiply to the two estimates to obtain (-0.147164 * 0.074885 = -0.01102038). However as mentioned we would not know what its standard error would be. 

| Model Output |
|--------------|
| <img width="498" height="306" alt="Screenshot 2025-09-30 at 11 51 03 AM" src="https://github.com/user-attachments/assets/da13f3cf-f3a5-4a81-8747-69634468872e" /> |

### Using the delta method with `deltamethod()`

- With out model output we can extract the information that is meaningful to us, which is the slope estimates from the model (not the y-intercept) and the variance-covariance matrix (which we can extract using `vcov()`) of the slopes. 
- We then use the `deltamethod()` function to specify the transformation that we want, which for this guide is the product of the two slopes.
- Additionally we also reran the code to produce standard errors for the product, the sum, and the difference between the slopes using a list.   
- It is important to note that we did fit a **linear model**, thus there is not much complexity in this problem- but that will change the second we start working with nonlinear models!

```
# Extract the beta coefficients
b <- coef(fit)
theta <- b[c("x", "z")] # Only care about the slopes

# Extract the variance of the betas
v <- vcov(fit)[c("x", "z"), c("x", "z")]

# Calculate the standard error using the delta method
library(msm)
std.err <- deltamethod(~(x1*x2), theta, v)

# Calculate the standard error using the delta method of multiple nonlinear parameters
std.err2 <- deltamethod(list(~(x1*x2),~(x1+x2), ~(x1-x2)), theta, v)
```

- Below we have the standard errors calculated by the `deltamethod()` function. We can see that this process is pretty straightforward. 

| Standard Error Output |
|----------------------|
| <img width="300" height="77" alt="Screenshot 2025-09-30 at 12 03 01 PM" src="https://github.com/user-attachments/assets/f6d6e6bc-d18b-4770-beab-8c8766df0c05" /> |


 
