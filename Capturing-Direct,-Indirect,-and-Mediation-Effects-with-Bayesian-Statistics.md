# Overview
This wikipage will be recalculating estimates from the examples used in [Intermediate Path Analysis Examples in R](https://github.com/Private-Projects237/Statistics/wiki/Intermediate-Path-Analysis-Examples-in-R). The goal is to understand how to capture direct, indirect, and mediation effects using Bayesian statistics. Specifically, the `brm()` function from the 'brms' package. To validate that the estimate we are obtaining are actually representing what we think they are, we will be comparing the outputs specifically to the examples from the path analysis wiki. 

# Example 1: Multiple Regression (No Multicollinearity)
#### Generating the data
```
# These are the same examples from the 'Intermediate Path Analysis Examples.R'
# Load required packages
library(tidyverse)
library(MASS)    
library(kableExtra)

# Set seed for reproducibility
set.seed(123)

# Set population parameters
b0 = .5
b1 = -.05
b2 = -.06
b3 = -.04
sig = .12 # more appropriate for logistic model

# Step 1: Generate synthetic data
n <- 5000  # Sample size

# Create a correlation matrix (moderate correlations)
cov_matrix <- matrix(c(
  1.0, 0.5, 0.4,
  0.5, 1.0, 0.55,
  0.4, 0.55, 1.0
), nrow = 3)

# Generate predictors from multivariate normal distribution
predictors <- mvrnorm(n, mu = c(0, 0, 0), Sigma = cov_matrix)

# Create data frame with new variable names
data <- data.frame(
  x1 = predictors[, 1],  # anxiety
  x2 = predictors[, 2],  # depression
  x3 = predictors[, 3]   # stress
)

# Generate a linear predictor with noise
data$y <- b0 + b1 * data$x1 + b2 * data$x2 + b3 * data$x3 + rnorm(n, mean =0, sd = sig)

# Force the outcome to be between 0 and 100
data$y <- pmax(0, pmin(1, data$y ))
```
#### Specifying and running the model
```
# Run the Bayesian Model
mul_bay <- brm(
  y ~ x1 + x2 + x3,  # Same formula as lm()
  data = data,
  family = gaussian(),  # Continuous outcome (default link = identity)
  chains = 4,
  cores = 4,
  seed = 123
)


```
#### Model Output
```
# Model output summary
summary(mul_bay)

# Extract the parameters
round(fixef(mul_bay),2) # fixed effects
round(VarCorr(mul_bay)$residual__$sd,2) # sigma
round(bayes_R2(mul_bay), 2) # r^2
check_collinearity(mul_bay) # Checks multicollinearity
suppressMessages(suppressWarnings(
  standardize_parameters(mul_bay, method = "refit", verbose = FALSE))) # Standardized betas- removes annoying message
```
There is a lot of good information that is presented from the model summary. Starting at the top, we see that the model was `y ~ x1 + x2 + x3`, which is the multiple regression we intended to model. Then we see that there are 5000 observations within the dataset, which is correct. Moving to the 'Regression Coefficients', here we see all of the unstandardized beta coefficients and the y-intercept. There are no p-values but there are clearly 95% CI and we can see that they along with the standard errors are very very small, indicating that we can have a lot of confidence that are our estimates represent the true population estimates (which they do!). The in the 'Further Distributional Parameters', we see that the residual standard error is also present. Thus the bayesian model was able to reproduce the fixed effects along with the one random effect for the errors. In comparison to the path analysis model, we see that the estimates are identical!

| Model Summary | Path Analysis Model (Unstandardized) |
|---------------|--------------------------------------|
| <img width="617" alt="Screenshot 2025-06-24 at 12 20 36 AM" src="https://github.com/user-attachments/assets/22df9051-cb2b-49e1-aea8-f56871e8aa80" /> | ![Screenshot 2025-06-23 at 6 17 33 PM](https://github.com/user-attachments/assets/7ff8411c-314d-4edb-af47-fcd373ed59d6) | 

There are very cool functions that we can use to extract specific information from our Bayesian model. We can use functions like `fixef()` and `VarCorr()` to extract the unstandardized estimates. `bayes_R2()` will produce the coefficient of determination, which is nice (unsure if its for the outcome or for the full model), there is a test for vif through `check_collinearity()`, which is awesome! Lastly, we can convert our regressions into standardized beta coefficients using `standardize_parameters()`, and we see they also match that of the path analysis example. 

| Extracting Info From Model | Path Analysis (Standardized ) |
|----------------------------|-------------------------------|
| <img width="520" alt="Screenshot 2025-06-24 at 12 28 04 AM" src="https://github.com/user-attachments/assets/bd58f19b-6cb2-4f7d-ba35-24738ce08757" /> | ![Screenshot 2025-06-23 at 6 16 16 PM](https://github.com/user-attachments/assets/519cc73f-20e1-43f5-b9a4-24713e493d0f) |



