# Overview
The goal of this wikipage is to cover what the **delta method** is, when to use it, how does it work, and how to calculate it by hand or by using the `deltamethod()` function from 'msm' package. We will be using the following four guides to do this, thus we can have certainty in the results here to be accurate rather than me speculating. These guides are:

1. [Delta Method in R](https://lancebachmeier.com/computing/delta-method.html)
2. [How Can I Estimate The Standard Error of Transformed Regression Parameters In R Using The Delta Method? | R FAQ](https://stats.oarc.ucla.edu/r/faq/how-can-i-estimate-the-standard-error-of-transformed-regression-parameters-in-r-using-the-delta-method/)
3. [What is the Delta Method?](https://cran.r-project.org/web/packages/modmarg/vignettes/delta-method.html)
4. [The delta method and its implementation in R](https://www.r-bloggers.com/2019/03/the-delta-method-and-its-implementation-in-r/)

**The first two guides basically touch on everything that you need to know, the remaining two can make good practice**

However, because we can still be paranoid and rightfully so, we will be taking the calculated standard errors, converting them into 95% confidence intervals, and plotting them along with the fitted values. This plot will then be compared to the plots created by `plot_model()`, `emmip()`, and `predict()`. The first two functions are available in the 'sjPlot' and 'emmeans' package, respectively. The goal is to have a decent understanding of how to calculate standard errors using the delta method approach, of which all of the plotting functions are using under the hood.

**Disclaimer:** Because calculating a range of standard errors for the predicted values (across the levels of a predictor) is much more meaningful than just at single levels of the predictor, we will be deviating from the original guides by a decent amount!


# Part 1: Delta Method in R
- In this following example we will be generating dummy data (three variables) and then fitting a multiple regression with two continuous predictors. The output of the model will show three parameter estimates, one for the y-intercept and a slope for each of the predictors. Something interesting that we could test is whether the product of the two estimates is meaningful. Algebraically, we can take the slopes and multiply them, however the same cannot be done for their standard errors. Thus, we would have a product of the two estimates without knowing what its standard error would be, which is a problem!
- An approach to get those standard errors is to use the **delta method**. This is pretty complex, and it is not really talked about in terms of what is going on mathematically in the guide, but essentially we can use the information from the slopes and the variance-covariance matrix of the model to produce the standard errors for this product or for any other transformation that we want.
- Additionally, we can create lists which then produces several standard errors for different estimate transformations, or we can code for them one by one, the code below will be showing all of this and it will be relatively short since the guide is short.

### Creating a dummy dataset and fitting a multiple regression with `lm()`

```
# Load in packages
library(tidyverse)
library(ggplot2)
library(msm) # deltamethod()
library(patchwork)
library(sjPlot) # plot_model()
library(emmeans) # emmip()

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


# Part 2: How Can I Estimate The Standard Error of Transformed Regression Parameters In R Using The Delta Method?
- This section will be covering how to calculate standard errors by hand and showcasing how using the `deltamethod()` function simplifies this process. We start with an easy example first by fitting a simple linear regression model, and then calculating the standard error of the fitted value (y hat) when the predictor 'x' is equal to 5.5, which is a value slightly larger than the mean of that predictor. Since the focus is the standard error of the **fitted value**, we will need to look at all predictors within the model (including the y-intercept), which is different from calculating the standard error from the transformation of **only one estimate** (example 2)! 
- We need to kinda cover exactly what the **delta method** is doing and how it works mathematically. Essentially (this is my interpretation), we are taking our linear combination of predictors or a single predictor (estimate), transforming them in someway (we technically don't have to but most of the times we will), from these predictors get their partial derivatives (literally do calculus), which is called the **gradient**, transpose this vector, postmultiply it to the variance-covariance matrix of the fitted model (aka the variance of the beta estimates), and then postmultiply that by the gradient vector. This will give us the error variance of the transformed estimate, then we take the square root of this value to get the new standard error. 

```math

Var(G(X)) \approx \nabla G(\mu x)^T Cov(X) \nabla G(\mu x)

```
- Thus for the first example we will be calculating the standard error for the fitted value (y.hat) when the predictor 'x' is equal to 5.5 using the formula above. The **partial derivatives** that represent the gradient vector in linear models are very easy to calculate, we just use the values of the coefficients we want from our linear predictors. For example, in our case we would chose the value 1 for the intercept since we do not want to modify it and 5.5 for the predictor 'x', since that is the fitted value's standard error we are trying to calculate. We use the `vcov()` function on the fitted model to extract the variance-covariance matrix and do matrix algebra following the equation above. We will then use the `deltamethod()` function to produce the same standard error, which requires less work. 
- The second example is also pretty easy, but that is a consequence of the transformation we chose to do. Here we have a logit that represents the relationship between **math** score and being enrolled in an honors class (0 = no; 1 = yes). We can transform this logit into an odds ratio by taking the exponential, which is easily done using the `exp()` function. To calculate the gradient of this transformation, we need to calculate the **partial derivative** of the exponential of the logit estimate- funny enough the partial derivative of something being exponentiated is literally that thing being exponentiated- it's an interesting property of exponentiating numbers- thus that is what going into the gradient matrix. Since we only care about the standard error for math, we extract the variance of that estimate from the variance-covariance matrix instead of the whole matrix. Then we use the same formula to calculate the variance of the transformed estimate and take the square root to get the standard error. 
- Another thing that is interesting about this example is that we are directly calculating the standard error for a single estimate that we transformed, which is very different from incorporating the **whole linear combination** of predictors to get an se for the fitted values! 
- The third example is there to illustrate how the `deltamethod()` function makes our life much easier than calculating the standard errors by hand. In this problem we want to calculate the standard error of relative risk, where we are making a ratio of probabilities of success (binary outcome) from two different levels of the same continuous predictor. Here we also fit a logistic regression model and our main focus is comparing the probability of being enrolled in an honors class when a child is at level 50 of reading vs level 40 of reading. So basically we need to transform the logit into probabilities, one for when reading level is 50 and another for when reading level is 40 and then create a ratio from the two. In the manual approach, we would need to calculate the **partial derivatives** of both probabilities, which are noted as 'dgdb0' and 'dgdb1', then save that as a gradient vector, multiply it to the variance-covariance matrix of the estimates as the model, ten multiply it by the gradient vector + take the square root. The benefit of the `deltamethod()` function is that **we do not need to calculate the partial derivatives by hand**. Instead, we need to know what transformation we want to do and specify that into the 'g' argument within the `deltamethod()` function. 

#### Calculating Standard Error of Fitted Value in a Linear Model

- Doing the calculations by hand is not bad since the partial derivatives are easy to calculate in a linear model. We use all estimates since we are interested in the standard error for a fitted value. 

```
# Set seed
set.seed(123)

# Generate dummy data
x <- 1:10
mean(x)
y <- c(1,3,3,4,5,7,7,8,9,10) #+ rnorm(10, mean = 0, sd = 2)

# Run a simple regression
m1 <- lm(y~x)

# Get the model summary
summary(m1)

# Calculate the standard error of y hat when x = 5.5 (by hand)
grad <- c(1, 5.5) # partial derivatives
vb <- vcov(m1) # variance-covariance matrix
vG <- t(grad) %*% vb %*% grad # error variance of fitted values
sqrt(vG) # standard error of fitted value

# Calculate the standard error of y hat when x = 5.5 
deltamethod(~ x1 + 5.5*x2, coef(m1), vcov(m1)) # se of fitted value
```

| Standard Error For Fitted Value Using Hand and `deltamethod()` approach |
|-------|
| <img width="148" height="136" alt="Screenshot 2025-10-01 at 3 52 04 PM" src="https://github.com/user-attachments/assets/72c7fc7b-f772-4671-bdae-b9a0a4d3126b" /> |


#### Calculating Standard Error of A Single Estimate in a Logistic Model

- Doing the calculations by hand is not also not bad since the partial derivative for exp(logit) is literally exp(logit). Here we are simply getting an error estimate for the transformed estimate, not for the fitted values, thus we do not include information from any of the other predictors. 

```
# Load in a dataset where we will model a binary variable
d <- read.csv("https://stats.idre.ucla.edu/stat/data/hsbdemo.csv")
d$honors <- factor(d$honors, levels=c("not enrolled", "enrolled"))

# Fit a logistic regression
m3 <- glm(honors ~ female + math + read, data=d, family=binomial)
summary(m3) # logits

# Convert logit to odds ratio
b2 <- coef(m3)[3]
exp(b2)

# Calculate the standard error of exp(b2) by hand
# Calculate the gradient (derivative of exp(b2) is exp(b2))
grad <- exp(b2)

# Obtain the variance that corresponds to b2
vb2 <- vcov(m3)[3,3]
vb2

# Calculate the standard error of exp(b2)
vG <- grad %*% vb2 %*% grad
sqrt(vG)

# Calculate the standard error of exp(b2) using deltamethod()
library(msm)
deltamethod(g = ~ exp(x1), b2, vb2)
```

| Standard Error For `exp()` Logit Using Hand and `deltamethod()` approach |
|-------|
| <img width="148" height="136" alt="Screenshot 2025-10-01 at 3 54 02 PM" src="https://github.com/user-attachments/assets/b09c50b0-e8dd-449e-8d66-9480558cfd31" /> |

#### Calculating Standard Error of A Relative Risk Ratio from a Logistic Model

- **Relative risk** is basically taking the proportion for success (outcome) of two groups and then creating a ratio (dividing one by the other). In this example, the proportions represent fitted values (predicted probabilities) that are calculated from the model estimates. Our model estimates from the logistic regression are logits, so they would have to be transformed into probabilities. 
However, we are interested in the predicted probabilities for when reading level is 40 and when its 50, which will give us two predicted probabilities. We then divide one by the other to create the relative risk ratio. What is interesting about this example is we are generating relative risk ratios from probabilities generated at different levels of one continuous predictor rather than by a factor in the model, which is cool.
- The takeaway from this example is that once we calculate the probabilities, we would need to calculate the partial derivatives to generate the gradient vector, which is hard and tedious (but possible). Using the `deltamethod()` function does the partial derivate calculation for us, but we still need to know how to transform a logit into a proportion!

```math
P = \frac{1}{1 + exp(-(\beta_0 + x_1\beta_1))}

```


```
# Load in the data
d <- read.csv("https://stats.idre.ucla.edu/stat/data/hsbdemo.csv")
d$honors <- factor(d$honors, levels=c("not enrolled", "enrolled"))

# Run the model
m4 <- glm(honors ~ read, data=d, family=binomial)

# Show the model summary
summary(m4)

# Use predict to get point estimate of relative risk at read=50/read=40
p50 <- predict(m4, newdata = data.frame(read=50), type = "response")
p40 <- predict(m4, newdata = data.frame(read=40), type = "response")
rel_risk <- p50/p40
rel_risk # students with reading score 50 are 3.33 times are likely to be enrolled in honors than reading score of 40

# Calculating standard error of relative risk by hand :(
# Part 1: Calculating the gradient (partial derivative vector)
x1 <- 50
x2 <- 40
b0 <- coef(m4)[1]
b1 <- coef(m4)[2]
e1 <- exp(-b0 - 50*b1)
e2 <- exp(-b0 - 40*b1)
p1 <- 1/(1+e1)
p2 <- 1/(1+e2)
dgdb0 <- -e2*p1 + (1+e2)*p1*(1-p1)
dgdb1 <- -x2*e2*p1 + (1+e2)*x1*p1*(1-p1)
grad <- c(dgdb0, dgdb1)

# Part 2: Post multiply gradient to variance-covariance matrix to get error variance
vG <- t(grad) %*% vcov(m4) %*% (grad)
sqrt(vG)

# Skipping calculating gradient by using `deltamethod()` directly (need to know your transformations)
deltamethod(~(1 + exp(-x1 - 40*x2))/(1 + exp(-x1 - 50*x2)), c(b0, b1), vcov(m4))
```
 
| Standard Error For Relative Risk Ratio (Probabilities) Using Hand and `deltamethod()` approach |
|-------|
| <img width="148" height="136" alt="Screenshot 2025-10-01 at 4 01 51 PM" src="https://github.com/user-attachments/assets/400a983d-c07c-446b-b4f6-5e13b2be698a" />|


# Part 2 (Part 2): How Can I Estimate The Standard Error of Transformed Regression Parameters In R Using The Delta Method?
- Here we showcase the code that we used from `plot_model()`, `emmip()`, and `predict()` to show the fitted values in the logit scale and their 95% CI and to also show the fitted values as probabilities along with their 95% CI. 
- There are pros and cons to each of these approaches that should be discussed. For starters, and to the best of our knowledge, the `plot_model()` function **does not** produce predicted values at the transformed scale. So for a logistic regression, this function will only return the predicted probabilities but not the predicted logits, which is annoying. Additionally, the second you have factors in your model, which we do in example 2, the `predict()` function will not be able to produce for your the marginal means (slopes) that you would like, instead it will give you slopes for the different levels of each factor! Based on this, the best approach to use that can produce slopes at the transformed or back-transformed scale and produce marginal estimates correctly instead of those for levels of a factor is `emmip()`! The only drawback is that it's the ugliest of the three approaches. Also, since the `predict()` function uses the `deltamethod()` internally, the same problems mentioned for `predict()` will unfortunately transfer to us when using `deltamethod()`. There is probably a way to fix this but nor sure yet how to do it.


#### Plotting Predicted Logits and their 95% CI 

```
# Add more to this code (plotting)
p1 <- emmip(m3, ~ math, at = list(math = seq(min(d$math), max(d$math), length.out = 50)), CI = TRUE) + theme_classic()

fit_df <- data.frame(female = rep(c("male", "female"), each = 100),
                     math = seq(min(d$math), max(d$math), length.out = 100),
                     read = mean(d$read))

fit_df$fit.val <- predict(m3, newdata = fit_df, se.fit=T)$fit
fit_df$se.val <- predict(m3, newdata = fit_df, se.fit=T)$se.fit
fit_df$LCL <- fit_df$fit.val - 1.96 * fit_df$se.val
fit_df$UCL <- fit_df$fit.val + 1.96 * fit_df$se.val

# Remove males from the dataset (to keep it simple)
fit_df <- filter(fit_df, female != "male")

p2 <- d %>%
  ggplot() +
  geom_line(data = fit_df, aes(x = math, y = fit.val)) +
  geom_ribbon(data = fit_df, aes(x = math , y = fit.val, ymin= LCL, ymax= UCL), alpha = .2) +
  theme_classic()

# plot the two graphs
p1 + p2

# Obtaining the standard errors of the fitted values using the deltamethod() function
coefs = coef(m3)
V = vcov(m3)
se_delta <- numeric(nrow(fit_df))

# Run a for loop
for(ii in 1:nrow(fit_df)){
  g = as.formula(paste0("~ x1 + x2 * ", 0, "+ x3 * ", fit_df$math[ii], "+ x4 *", fit_df$read[1]))
  se_delta[ii] <- deltamethod(g = g, mean = coefs, cov = V, ses = TRUE)
}
fit_df$se_delta <- se_delta

fit_df$LCL2 <- fit_df$fit.val - 1.96 * fit_df$se_delta
fit_df$UCL2 <- fit_df$fit.val + 1.96 * fit_df$se_delta

# Plot the standard errors for the fitted values of y across the levels of x
d %>%
  mutate(honors = ifelse(honors == "not enrolled", 0, 1)) %>%
  ggplot(aes(x = math, y = honors)) +
  geom_line(data = fit_df, aes(x= math, y = fit.val)) +
  geom_ribbon(data = fit_df, aes(x = math , y = fit.val, ymin= LCL2, ymax= UCL2), alpha = .2, fill = "blue") +
  theme_classic()
```

| Using `emmip()` and `predict()` | Using `deltamethod()` and `ggplot()` |
|---------------------------------|--------------------------------------|
| <img width="783" height="497" alt="Screenshot 2025-10-01 at 4 49 14 PM" src="https://github.com/user-attachments/assets/0fef1b19-6e80-4f16-87e9-72892232b880" /> | <img width="506" height="417" alt="Screenshot 2025-10-01 at 4 50 43 PM" src="https://github.com/user-attachments/assets/13cee41a-809b-4d23-8ea2-4f28f637eaf3" /> |

#### Plotting Predicted Probabilities and their 95% CI 

```
# Add more to this code (plotting)
p1 <- plot_model(m4, type = "pred", terms = c("read[all]")) + theme_classic()
p2 <- emmip(m4, ~ read, at = list(read = seq(min(d$read), max(d$read), length.out = 50)), type = "response",CI = TRUE) + theme_classic()

fit_df <- data.frame(read = seq(min(d$read), max(d$read), length.out = 100))
                     
fit_df$fit.val <- predict(m4, newdata = fit_df, type = "response",se.fit=T)$fit
fit_df$se.val <- predict(m4, newdata = fit_df, type = "response", se.fit=T)$se.fit
fit_df$LCL <- fit_df$fit.val - 1.96 * fit_df$se.val
fit_df$UCL <- fit_df$fit.val + 1.96 * fit_df$se.val


# Remove males from the dataset (to keep it simple)
p3 <- d %>%
  ggplot() +
  geom_line(data = fit_df, aes(x = read, y = fit.val)) +
  geom_ribbon(data = fit_df, aes(x = read , y = fit.val, ymin= LCL, ymax= UCL), alpha = .2) +
  theme_classic()

# Plot the three graphs
p1 + p2 + p3 # limitations :(

# Obtaining the standard errors of the fitted values using the deltamethod() function
coefs = coef(m4)
V = vcov(m4)
se_delta <- numeric(nrow(fit_df))

# Run a for loop
for(ii in 1:nrow(fit_df)){
  g = as.formula(paste0("~ 1/(1 + exp(-x1 - x2 *", fit_df$read[ii],"))"))
  se_delta[ii] <- deltamethod(g = g, mean = coefs, cov = V, ses = TRUE)
}

fit_df$se_delta <- se_delta

fit_df$LCL2 <- fit_df$fit.val - 1.96 * fit_df$se_delta
fit_df$UCL2 <- fit_df$fit.val + 1.96 * fit_df$se_delta

# Plot the standard errors for the fitted values of y across the levels of x
d %>%
  mutate(honors = ifelse(honors == "not enrolled", 0, 1)) %>%
  ggplot(aes(x = read, y = honors)) +
  geom_line(data = fit_df, aes(x= read, y = fit.val)) +
  geom_ribbon(data = fit_df, aes(x = read , y = fit.val, ymin= LCL2, ymax= UCL2), alpha = .2, fill = "blue") +
  theme_classic()
```

| Using `plot_model()`, `emmip()` and `predict()` | Using `deltamethod()` and `ggplot()` |
|-------------------------------------------------|--------------------------------------|
| <img width="835" height="452" alt="Screenshot 2025-10-01 at 5 09 47 PM" src="https://github.com/user-attachments/assets/56db17fe-1d91-4f29-a94c-15aa4604a8c5" /> | <img width="526" height="384" alt="Screenshot 2025-10-01 at 5 10 15 PM" src="https://github.com/user-attachments/assets/c0b49092-64fd-40cf-acc3-22af13808acc" /> |




