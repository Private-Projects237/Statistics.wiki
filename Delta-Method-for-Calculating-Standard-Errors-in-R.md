# Overview
The goal of this wikipage is to cover what the **delta method** is, when to use it, how does it work, and how to calculate it by hand or by using the `deltamethod()` function from 'msm' package. We will be using the following four guides to do this, thus we can have certainty in the results here to be accurate rather than me speculating. These guides are:

1. [Delta Method in R](https://lancebachmeier.com/computing/delta-method.html)
2. [How Can I Estimate The Standard Error of Transformed Regression Parameters In R Using The Delta Method? | R FAQ](https://stats.oarc.ucla.edu/r/faq/how-can-i-estimate-the-standard-error-of-transformed-regression-parameters-in-r-using-the-delta-method/)
3. [What is the Delta Method?](https://cran.r-project.org/web/packages/modmarg/vignettes/delta-method.html)
4. [The delta method and its implementation in R](https://www.r-bloggers.com/2019/03/the-delta-method-and-its-implementation-in-r/)


However, because we can still be paranoid and rightfully so, we will be taking the calculated standard errors, converting them into 95% confidence intervals, and plotting them along with the fitted values. This plot will then be compared to the plots created by `plot_model()`, `emmip()`, and `predict()`. The first two functions are available in the 'sjPlot' and 'emmeans' package, respectively. The goal is to have a decent understanding of how to calculate standard errors using the delta method approach, of which all of the plotting functions are using under the hood.

**Disclaimer:** Because calculating a range of standard errors for the predicted values (across the levels of a predictor) is much more meaningful than just at single levels of the predictor, we will be deviating from the original guides by a decent amount!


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


# Part 1 (Part 2): Delta Method in R (Creating 95% CI)
- Above we covered basically most of what was mentioned in the guide, this next portion is going to expand on what was covered by showing different ways to calculate the standard errors, using that information to create 95% confidence intervals, and then plotting to compare. 
- As mentioned, there are three functions that we can use to plot fitted values and 95% confidence intervals. These are `plot_model()`, `emmip()`, and the `predict()` function in conjunction with `ggplot()`. From these approaches, only the predict function is able to generate the standard errors directly using the delta method, which is good because we can use that to then compare to the ones we calculate using the `deltamethod()` function. 
- From these functions, the `plot_model()` is the easiest to use and I recommend writing the code for it first to get a clear picture of the relationship between the predictor and the outcome. Now, since there are two predictors in the model, both of which are continuous, the slope that is produced by the plot was calculate from the relationship between x and y when at the mean of z! 
- The `emmip()` function is a bit more tricky because you need to specify a range for the x predictor in order to plot it. If that is failed to be specified then by default the plot will only show one predicted value and its 95% CI at the mean of x. 
- The `predict()` function is by far the most tedious but the most rewarding since it really focuses you to think about the process. We need to generate a dataset that contains a range of x values we want to predict (similar to how `emmip()` works, then we need to specify that we want to predict values when the other covariate ('z') is at its mean. Afterwards, we can obtain both the fitted values and the standard errors for the levels of the predictor x using the `predict()` function with the 'se.fit' argument set to true. With this information, we just take the fitted values and subtract or add 1.95 times its respective standard error to create the 95% confidence interval. Using `ggplot()` we can insert this information into a scatterplot using the `geom_line()` for the fitted values and the `geom_ribbon()` for the 95% CI. 

#### Plotting fitted values and 95% CI with well known functions

```
# Add more to this code (plotting)
library(patchwork)
library(sjPlot)
library(emmeans)
p1 <- plot_model(fit, type = "pred", terms = "x") + theme_classic()
p2 <- emmip(fit, ~ x, at = list(x = seq(min(x), max(x), length.out = 50)), CI = TRUE) + theme_classic()

fit_df <- data.frame(x = seq(min(x), max(x), length.out = 100),
                     z = mean(z))
fit_df$fit.val <- predict(fit, newdata = fit_df, se.fit=T)$fit
fit_df$se.val <- predict(fit, newdata = fit_df, se.fit=T)$se.fit
fit_df$LCL <- fit_df$fit.val - 1.96 * fit_df$se.val
fit_df$UCL <- fit_df$fit.val + 1.96 * fit_df$se.val

p3 <- data.frame(x=x, y=y) %>%
  ggplot(aes(x = x, y = y)) +
  geom_point() +
  geom_line(data = fit_df, aes(x=x, y = fit.val)) +
  geom_ribbon(data = fit_df, aes(x = x , y = fit.val, ymin= LCL, ymax= UCL), alpha = .2) +
  coord_cartesian(ylim = c(-1, 1)) +
  theme_classic()

# Plot the three graphs
p1 + p2 + p3
```

| `plot_model()`, `emmip()`, and `predict()` with `ggplot()` For Fitted Values and 95% CI|
|----------------------------------------------------------------------------------------|
| <img width="1163" height="498" alt="Screenshot 2025-09-30 at 11 19 55 PM" src="https://github.com/user-attachments/assets/5f51197f-e39a-4170-9aaa-0e4488fa0616" /> |


#### Plotting fitted values and 95% CI directly from `deltamethod()` output

```
# Obtaining the standard errors of the fitted values using the deltamethod() function
coefs = coef(fit)
V = vcov(fit)
se_delta <- numeric(nrow(fit_df))

# Run a for loop
for(ii in 1:nrow(fit_df)){
  g = as.formula(paste0("~ x1 + x2 * ", fit_df$x[ii], "+ x3 * ", fit_df$z[1]))
  se_delta[ii] <- deltamethod(g = g, mean = coefs, cov = V, ses = TRUE)
}
fit_df$se_delta <- se_delta

fit_df$LCL2 <- fit_df$fit.val - 1.96 * fit_df$se_delta
fit_df$UCL2 <- fit_df$fit.val + 1.96 * fit_df$se_delta

# Plot the standard errors for the fitted values of y across the levels of x
data.frame(x=x, y=y) %>%
  ggplot(aes(x = x, y = y)) +
  geom_point() +
  geom_line(data = fit_df, aes(x=x, y = fit.val)) +
  geom_ribbon(data = fit_df, aes(x = x , y = fit.val, ymin= LCL2, ymax= UCL2), alpha = .2, fill = "blue") +
  coord_cartesian(ylim = c(-1, 1)) +
  theme_classic()
```
 
| `deltamethod()` with `ggplot()` For Fitted Values and 95% CI|
|-------------------------------------------------------------|
| <img width="500" height="400" alt="Screenshot 2025-09-30 at 11 21 35 PM" src="https://github.com/user-attachments/assets/157eeb95-f9a4-486e-b098-d5269ac2788b" /> |


