# Overview
In this guide, we will be simulating data to demonstrate how linear mixed-effects models work. These models are a bit complex, mainly because the models essentially have their own adjustment factor embedded within them. Thus, trying to correspond variance estimates back to the data many times will lead to large discrepencies due to this correct factor. Regardless, we will be showing several examples and showcasing different functions to make sense of these types of models. Additionally, we decided to explore this using the `lme()` function from the 'nlme' package rather than the `lmer()` function from the 'lme4' package since the former allows us to specify error structures, which will be important for later. 

# Part 1: Understanding Different Aspects of an Empty Model

We will first start by specifying an **empty model**. This is important because it will help us get familiar with the different estimates from the model, which we can later build on by estimating more fixed or random effects. To begin, a linear mixed effects model can be thought of as the following formula:


```math
\mathbf{y} = \mathbf{X}\boldsymbol{\beta} + \mathbf{Z}\mathbf{u} + \boldsymbol{\varepsilon}
```
```math
\mathbf{u} \sim \mathcal{N}(\mathbf{0}, \mathbf{G})
```
```math
\boldsymbol{\varepsilon} \sim \mathcal{N}(\mathbf{0}, \mathbf{R})
```

Basically what this is saying is that our outcome of interest can be separated into different components, such as a component for the fixed effects, one for the random effects, and the last one for the residuals. Important note, statisticians consider residuals as a random effect as well but for simplicity this guide will only refer to random intercepts or slopes as random effects. In an empty model, the fixed effect is just the **intercept**, which is the sample mean of the data. However, we are much more interested in the variances of both the intercepts and the residuals instead, which we summed should be very close to the variance of the outcome. Let's investigate this now with some simulated data.

When simulating the model, we specify exactly what values we would like to see for the intercept (true_mu), the standard deviation of the intercepts (true_sigma_u) and for the residuals (true_sigma). Since we specified an extremely large sample size, the estimates from the empty model should be very close to what we specified.

We fit the model using the `lme()` function and for this code to run we need to mention the fixed and random effects in separate arguments. 

### Specifying the model 

```
# Load in packages
library(tidyverse)
library(nlme)      # for lme()

# Set the seed
set.seed(123)

# Parameters for simulation (these are the "true" values)
n_subj <- 2000
n_obs  <- 185
true_mu <- 10 # grand mean
true_sigma_u <- 5  # random intercept SD
true_sigma <- 10  # residual SD

# Create the data frame (long format)
data <- expand.grid(subject = factor(1:n_subj), 
                    obs     = 1:n_obs) 

# Simulate the random intercepts (one per subject)
u <- rnorm(n_subj, mean = 0, sd = true_sigma_u)

# Simulate the outcome: y = mu + u_subject + e
data$y <- true_mu + u[as.numeric(data$subject)] + rnorm(nrow(data), mean = 0, sd = true_sigma) 

# Change the variable order
data <- select(data, obs, subject, y) %>%
  arrange(subject)

# Look at the raw data
head(data, 10)

# Fitting the model
model <- lme(y ~ 1,                     # fixed part: just the intercept
             random = ~ 1 | subject,    # random intercept per subject
             data = data)
```

The model summary gives us a lot of useful information. For example, we can see a section for the **random effects** and another for the **fixed effects**. Notice that the model produces the standard deviation for the random intercepts and the residuals and that these values very closely match the ones we specified during the data generation (5 and 10 respectively). Similarly we see that the intercept for the fixed effects, which in an empty model is the mean of the outcome, is also very close to the value we specified during data simulation. Thus we see the model did a very good job recovering the true parameters used for data generation. 

| Model Summary |
|---------------|
| <img width="517" height="385" alt="Screenshot 2026-02-14 at 9 38 50 PM" src="https://github.com/user-attachments/assets/3fed9aad-1a0e-4a2f-bf77-39b04b2bf740" /> |

### Summing the variance estimates

Next, let's discuss the variances more in depth. In an empty model there are two variances that are estimated, one for the random intercepts and one for the residuals. As we mentioned, the variance of the outcome is essentially split into a between-group portion which is due to the random intercepts and a within-group portion that is not explained by the random intercepts which goes into the residuals. Therefore, we should be able to recreate the variance of the outcome by taking the sum of both variance estimates, and we see below that we get very close to doing so!

```
# Recreating outcome variance with the sum of estimated variances
VarCorr(model)
var(data$y)
as.numeric(VarCorr(model)[[1]]) + as.numeric(VarCorr(model)[[2]])
```

The variance of the outcome is 125.3713 and we see that the sum of the variance estimates is 125.3837, which is very close! It is not the same because of that correction factor that we mentioned earlier. 

| Outcome Variance Partitioned |
|------------------------------|
| <img width="296" height="187" alt="Screenshot 2026-02-14 at 9 49 56 PM" src="https://github.com/user-attachments/assets/dafc4cdf-0a7a-47d8-a714-322a4c7ef440" /> |

### Calculating the Variances of Model Elements

Another thing we can do is investigate how the model elements relate back to the two variance estimates. What do I mean by this? Well each variance estimate is essentially derived by some values that were subtracted by their mean, squared, summed and then divided by the number of elements used to generate the calculation. These are the individual model elements which represent the actual random intercept for that observation and the residual for that observation. 

```
# Calculating the estimated variances from the elements
VarCorr(model)
var(ranef(model))
var(resid(model))
```

Thus below we see that when we try to recreate the variance estimates from the model elements, we get very close! 

| Variances Calculated from Model Elements |
|------------------------------------------|
| <img width="276" height="191" alt="Screenshot 2026-02-14 at 9 54 42 PM" src="https://github.com/user-attachments/assets/e536b54e-1fce-4b24-bb31-b2277e111a25" /> |

### Explicit Calculation of the Fitted Values

Lastly, like every model, we can use information from the model to produce fitted values which when subtracted from the observed values should result in the errors. In an empty model, there are two components that are contributing to the fitted values. The first is the intercept, which in this case is a fixed value that is basically the mean of the outcome. The next is the random intercept for the cluster of that observation. Thus, by taking the observed value subtracting it by the intercept and the cluster level random intercept we should reproduce the residuals.

```
# Create a dataset with observed, fitted and residual values
datt <- cbind(head(data$y,20),
              rep(fixef(model),20),
              head(rep(ranef(model)$`(Intercept)`, each = 20),20),
              head(data$y,20) - head(rep(ranef(model)$`(Intercept)` + rep(fixef(model),20), each = 20),20),
              head(resid(model),20))
row.names(datt) <- NULL
colnames(datt) <- c("Observed Score", "Grand Mean", "Random Effect", 
                    "Observed Score - (Random Effect + Grand Mean)", "Epsilon")
```

Below we see just how we were able to calculate fitted values from the intercept and the cluster level random intercept to produce the same residuals from the model by subtracting the fitted values from the observed scores. 

| Observed Minus Fitted Values |
|------------------------------|
| <img width="825" height="306" alt="Screenshot 2026-02-14 at 10 11 58 PM" src="https://github.com/user-attachments/assets/b50189e3-7319-4dab-b143-e4c9a4e77078" /> |
