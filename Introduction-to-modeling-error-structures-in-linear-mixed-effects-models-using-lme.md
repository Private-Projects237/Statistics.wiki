# Overview
The goal of this guide is to cover different ways to model error structures in linear mixed effects models. By default when modeling random intercepts, these types of models use **compound symmetry** when modeling the errors which in many cases will be okay. However, there will be times where the correlations for within-group factors are not fully accounted by the random effects, thus they will need to be modeled to produce the correct fixed effects standard errors. Here we will be simulating data and explaining compound symmetry, heterogenous compound symmetry, unstructured correlation structure, and fully unstructured residuals. You must already have some familiarity with the V and R matrix for this guide to make sense. For a review, please visit: [Introduction to linear mixed effects models using lme](https://github.com/Private-Projects237/Statistics/wiki/Introduction-to-linear-mixed-effects-models-using-lme). Anyway to model residual structures we must use the `lme()` function from the 'nlme' package since this is not possible to do using `lmer()` from the 'lme4' package. 

# Part 1: Compound Symmetric Errors

When it comes to modeling the error structure, what we are essentially trying to understand is the relationship between levels of a **within-group factor**. For context, let's say we have EEG data from 30 participants. Each participant has four datapoints, which are a measure of brain electrical activity at four locations (frontal, temporal, parietal, occipital). We will expect these datapoints to be correlated with each other because they are all measurements coming from the same person, thus they each have the same person's effect embedded within them. With a mixed-effects model, we can essentially estimate just how much these data points are influenced from the person's effect and isolate that information into the random intercepts. Thus, if we were to correlate the levels of the within-group factor (topography) after accounting for the person effect embedded in the random intercepts, in other words, if we were to correlate the **conditional residuals**, we would expect the correlations to be near zero. 

This is the assumption made by modeling the error structure as **compound symmetric**, which is the default for mixed-effects models (again, only true if only modeling random intercepts). As a caveat, when discussing the compound symmetric error structure people typically refer to the V-matrix, but I like to think of it more in the context of the R-matrix. Anyway, because we expect the correlations between data points within topography to be due mostly to person effects, after it is controlled for we do not expect for there to be non-zero correlations left. In addition, we would also expect the variance of the levels of the within-group factor to be similar to each other. 

Compound symmetry is by far the simplest error structure to model and it only requires **two parameter estimates**. These parameter estimates are tau (variance of the random intercepts) and the variance of the residuals. With the residual parameter estimate, we are able to use it as a global variance for each level of the within-group factor. The second parameter is the average expected correlation between the residuals of the within-group factor levels, and that is literally tau divided by the sum of tau and the residual variance (aka, the ICC). For more information on this, please visit: [What is compound symmetry in plain english?](https://stats.stackexchange.com/questions/15102/what-is-compound-symmetry-in-plain-english). The main takeaway is that the reason the default mixed-effect model uses compound symmetry is because by modeling the random intercepts, we essentially derive the remaining variance attributed to the residuals and we use both variance estimates to generate the V-matrix, aka the marginal residuals. 

A lot of information is being stated here, so the obvious question is why does this matter? Basically, specifying your error structure correctly results in more accurate standard errors for the fixed effects in the model. Thus, taking time to know what the default of the model is doing is good so if the compound symmetry structure does not explain our data well, we can use more complex error structures to better fit our data. 

**Another caveat: According to AI, the default error structure for mixed-effects model is not compound symmetry, it just happens that the math is identical when mixed-models include only random intercepts. For random slopes the math will be different. For the purposes of this guide, who cares.**. 

#### Generating a dataset

Below we are generating a dataset where the outcome is EEG activity for 50 subjects for four topographical regions. Parameters were specified for the fixed effects, the random intercepts, and the residuals. While not very informative now, the `mvrnorm()` is what allows us to generate complex residual structures, thus we are introducing it here to later build on this code template. The fixed effects are four means, each representing the expected EEG activity for the four brain regions, with the intercept representing the activity in the frontal region of the brain. There is another fixed effect, let's say it is a score on some cognitive assessment, and that has also been used to generate the outcome. Then there are two distribution estimates, one for the random intercepts and another for the residuals. 

```
# Load in packages
library(tidyverse)
library(nlme)      # for lme()
library(MASS, exclude = "select") # for mvrnorm, if not already loaded

# Set the seed
set.seed(123)

# Parameters for simulation (these are the "true" values)
n_subj <- 50
n_obs  <- 4
true_mu <- 30 # Intercept (frontal)
temp_mu <- -8
pari_mu <- 7
occi_mu <- 12
slope <- 2.5
true_sigma_u <- 12 # random intercept SD
true_sigma <- 18 # residual SD
true_rho <- 0 # make correlations between datapoints zero


# Create the data frame (long format)
data <- expand.grid(subject = factor(1:n_subj), 
                    datapoints     = 1:n_obs) 

# Create a topography variable
data <- data %>%
  mutate(topography = case_when(
    datapoints == 1 ~ "frontal",
    datapoints == 2 ~ "temporal",
    datapoints == 3 ~ "parietal",
    datapoints == 4 ~ "occipital"
  ))

# Create an x variable
data$x <- rnorm(n = nrow(data), mean = 0, sd = 1)

# Simulate the random intercepts (one per subject)
u <- rnorm(n_subj, mean = 0, sd = true_sigma_u)

# Create the covariance matrix for errors (compound symmetry)
R_cor <- true_rho * matrix(1, n_obs, n_obs) + (1 - true_rho) * diag(n_obs)
Sigma_cs <- true_sigma^2 * (diag(n_obs) * (1 - true_rho) + true_rho * matrix(1, n_obs, n_obs))

# Simulate the errors with compound symmetry 
e_matrix <- mvrnorm(n = n_subj, mu = rep(0, n_obs), Sigma = Sigma_cs)
e <- as.vector(e_matrix)

# Simulate the outcome: y = mu + pred + u_subject + e
data$y <- true_mu + temp_mu*(data$topography == "temporal") + pari_mu*(data$topography == "parietal") + 
  occi_mu*(data$topography == "occipital") + slope*data$x + u[as.numeric(data$subject)] + e 

# Change the variable order
data <- select(data, datapoints, topography, subject, x, y) %>%
  arrange(subject)
```

#### Understanding our data

```
# View the first 10 rows
head(data, 10)

# Let's get some descriptives
cbind(aggregate(y ~ topography, mean, data = data), 
      aggregate(y ~ topography, var, data = data))

# Lets view the correlation between topographies (should only be due to persons)
y_matrix <- matrix(data$y, nrow = n_subj, ncol = 4, byrow = TRUE) 
(top_cov <- round(cov(y_matrix), 3))
(top_cor <- round(cor(y_matrix), 3))

# Average pairwise correlations between topographies
mean(top_cov[upper.tri(top_cov)])
mean(top_cor[upper.tri(top_cor)])
```

Starting with the data descriptives, we can see that there are four data points for each subject and that they represent EEG information from a different topographical region (frontal, temporal, parietal, occipital). We used the `aggregate()` function to generate means and variances for this within-group factor. There appear to be obvious mean differences across the levels of topography, with higher EEG activity in the occipital region and lower in the temporal (this is dummy data, these values do not mean anything). Additionally, the variances of for each topographical region appear to be similar, with an average value of about 450ish. 

The variance-covariance matrix essentially has the same information on the diagonal as derived in the `aggregate()` output and it also provides the covariances among the levels. Now these are the raw covariances, made up of influences from the fixed effects, the random effects, and errors. So as is, right now these covariances are not that meaningful aside from the fact that there is some shared influence among them. The magnitude of this relationship is seen with the correlation matrix of this information, with an average correlation of 0.245 between topographical regions. Now that we understand our data (to an extent), we can run a model to start partitioning the variance of the EEG activity. 


| Data Descriptives | Within Factor Cov and Cor |
|-------------------|---------------------------|
| <img width="443" height="411" alt="Screenshot 2026-02-22 at 9 43 29 PM" src="https://github.com/user-attachments/assets/1cfb9fd4-fc8a-4f49-b0e5-9d2c1e5e0ecd" /> | <img width="430" height="343" alt="Screenshot 2026-02-22 at 9 43 53 PM" src="https://github.com/user-attachments/assets/bbc6ce1f-d337-4c54-a35e-fab7da3ad8a7" /> |


#### Fitting an empty mixed-effects model

```
# Fit an empty mixed effects model
empty_lme <- lme(fixed = y ~ 1,
                 random = ~ 1 | subject,
                 data = data)

# Print the ICC of the model
performance::icc(empty_lme)

# Summary output
summary(empty_lme)
```

From the correlation between the topographical region that we saw in the raw correlation matrix (0.245), we see that in the model 0.154 was due to the person effect. This is what the intra class correlation (ICC) essentially representing, the proportion of variance from the outcome explained by the between group level factor, which in this dataset is people because we have datapoints nested within people. Aside from that, we see that the model produced three estimates which are close to the parameters we specified when simulating the dataset, these are the fixed-effects intercept, the standard deviation of the random intercepts and the standard deviation of the residuals. 

| Model Output |
|--------------|
| <img width="524" height="535" alt="Screenshot 2026-02-22 at 9 55 24 PM" src="https://github.com/user-attachments/assets/3197c255-47a0-4c1d-bca9-e16af6b4d663" /> |

#### Investigating the V and R matrix (Estimates)

```
# Produce the V and R-Matrix
getVarCov(empty_lme, type = "marginal"); round(cov2cor(getVarCov(empty_lme, type = "marginal")[[1]]),3)
getVarCov(empty_lme, type = "conditional"); cov2cor(getVarCov(empty_lme, type = "conditional")[[1]])
```

As a review, in mixed-effects models there are two types of fitted values that can be produced. One that uses information only from the fixed effects and another that uses that information plus the random effects (the random intercepts). Thus, since there are two types of fitted values there are also two types of residuals. The residuals derived from only the fixed effects, which means that the random effect related errors are embedded within it is known as **marginal residuals** (V-matrix). On the contrast, the residuals that take into account the random intercepts with the fixed effects are the **conditional residuals** (R-matrix).

Starting with the R-matrix, we see the residual variance for each level is fixed at 452.95. This value is the same as the square of the residual standard deviation: 21.282535^2 = 452.9463. The V-matrix is just the R-matrix plus an equally sized matrix that has the same value for each cell, which is tau. So the off-diagonals for the V-matrix represent tau while on the diagonal is the sum of the variance estimates, which in an empty model reproduces the variance of the outcome. 

| V-matrix | R-matrix |
|----------|----------|
| <img width="409" height="246" alt="Screenshot 2026-02-22 at 10 05 57 PM" src="https://github.com/user-attachments/assets/8d500da9-f198-4eee-934e-6622e4dfea73" /> | <img width="404" height="246" alt="Screenshot 2026-02-22 at 10 06 15 PM" src="https://github.com/user-attachments/assets/1e8a88db-b3f9-47e5-bc4b-ebf5e5323412" /> |

### Assessing the Raw Conditional Residuals

```
# Produce the conditional residual correlations between topography
cond_resid <- empty_lme$residuals[,2]
cond_resid_matrix <- matrix(cond_resid, nrow = n_subj, ncol = 4, byrow = TRUE)
(top_res_cov <- round(cov(cond_resid_matrix), 3))
(top_res_cor <- round(cor(cond_resid_matrix), 3))

# Average pairwise correlations between topographies residuals
mean(top_res_cov[upper.tri(top_res_cov)])
mean(top_res_cor[upper.tri(top_res_cor)])
```
Below we have the covariance and correlation of the **conditional residuals** organized inside the within-group factor. Basically, the output from the model was a single vector of residuals, and it was organized into a matrix below to examine how well the error structure estimates from the V-matrix (tau and residual variance) are explaining our data. Based on this, it looks fine and notice how the average correlation between the levels of topography after accounting for the random intercepts is basically zero. 

| Raw Conditional Residual Var and Cor |
|--------------------------------------|
| <img width="350" height="341" alt="Screenshot 2026-02-23 at 1 10 07 AM" src="https://github.com/user-attachments/assets/f5417be0-d3e9-419c-93bb-5e6260e7a3e9" /> | 

#### Fitting Fixed Effects

```
# Fit a model with fixed effects
full_lme <- lme(fixed = y ~ x + topography,
               random = ~ 1 | subject,
               data = data)

# Print the 'ICC' of the model
performance::icc(full_lme)

# Model summary
summary(full_lme)
```

Now we introduce the fixed effects into the model. We are not so interested in interpreting them since it is the same as with any regression model. Instead we are more interested in how this affects the variance of the random intercepts and the residuals. For starters, the 'ICC' has increased by quite a bit from the introduction of the fixed effects. What is going on? Well first let's start by stating that the value presented below is not technically the ICC- this is because this mathematical calculation of dividing tau by itself summed to the residual variance is only considered the ICC in an empty model. Next, since we just mentioned what the formula is doing, mathematically there are two ways for an 'ICC' to increase from introducing fixed effects into the model, if more of the residual variance is explained from the fixed effects while the random intercepts are not explained to the same degree, or if introducing fixed effects reshapes how close the data points (marginal residuals) are from each other, influencing its random intercept. In this example, both seemed to be at play since the variance for the random intercepts increased compared to the empty model while that variance of the residuals decreased. 


| Model Output |
|--------------|
| <img width="496" height="457" alt="Screenshot 2026-02-23 at 9 52 50 AM" src="https://github.com/user-attachments/assets/6fd5cfbb-6d2c-4069-9ad9-9a130cc67b92" /> |


#### Investigating the V and R matrix (Estimates)

```
# Get the V and R-Matrix
getVarCov(full_lme, type = "marginal"); round(cov2cor(getVarCov(full_lme, type = "marginal")[[1]]),3)
getVarCov(full_lme, type = "conditional"); cov2cor(getVarCov(full_lme, type = "conditional")[[1]])
```

We see that V-matrix is still displayed as compound symmetric. The main difference here is that the variance of the residuals, both for the marginal and conditional is now smaller than what it was for the empty model, showing how introducing fixed effects was able to account for some of the residual variance. 


| V-matrix | R-matrix |
|----------|----------|
| <img width="409" height="233" alt="Screenshot 2026-02-23 at 10 19 09 AM" src="https://github.com/user-attachments/assets/1621d972-cef7-4b27-be5e-1c6294d21260" /> | <img width="402" height="231" alt="Screenshot 2026-02-23 at 10 19 36 AM" src="https://github.com/user-attachments/assets/52709410-786b-47a4-9756-75ca012e743f" /> |

# Part 2: Heterogenous Compound Symmetry

For this section, we will be introducing **heterogenous compound symmetry**. This is a case where we suspect that the variance of the within-group factor differs on its level. For example, in our example this could mean that for some of the topographical regions there is a lot more variance or noise in comparison to another. In these cases, we can tell the model to essentially estimate the variance of each level of the factor instead of using one global estimate while keeping the correlations among them as the same value. 

#### Generating a dataset

```
# Load in packages
library(tidyverse)
library(nlme)      # for lme()

# Set the seed
set.seed(123)

# Parameters for simulation (these are the "true" values)
n_subj <- 30
n_obs  <- 4
true_mu <- 10 # Intercept (frontal)
temp_mu <- -2
pari_mu <- 2
occi_mu <- 4
slope <- 2
true_sigma_u <- 8 # random intercept SD
true_rho <- 0 # make correlations between datapoints zero

# Specify variance heterogeneity (These are technically sd)
sigma_frontal <- 9
sigma_temporal <- 12
sigma_parietal <- 7
sigma_occipital <- 20

# Create the data frame (long format)
data <- expand.grid(subject = factor(1:n_subj), 
                    datapoints     = 1:n_obs) 

# Create a topography variable
data <- data %>%
  mutate(topography = case_when(
    datapoints == 1 ~ "frontal",
    datapoints == 2 ~ "temporal",
    datapoints == 3 ~ "parietal",
    datapoints == 4 ~ "occipital"
  ))

# Create an x variable
data$x <- rnorm(n = nrow(data), mean = 0, sd = 1)

# Simulate the random intercepts (one per subject)
u <- rnorm(n_subj, mean = 0, sd = true_sigma_u)

# Vector of SDs in the order of datapoints (1=frontal, 2=temporal, 3=parietal, 4=occipital)
true_sigma_vec <- c(sigma_frontal, sigma_temporal, sigma_parietal, sigma_occipital)

# Build the heterogeneous compound symmetry correlation matrix
R_cor <- true_rho * matrix(1, n_obs, n_obs) + (1 - true_rho) * diag(n_obs)
Sigma_csh <- diag(true_sigma_vec) %*% R_cor %*% diag(true_sigma_vec)

# Simulate the errors using Heterogenous Compound Symmetry
e_matrix <- mvrnorm(n = n_subj, mu = rep(0, n_obs), Sigma = Sigma_csh)
e <- as.vector(e_matrix)

# Simulate the outcome: y = mu + pred + u_subject + e
data$y <- true_mu + temp_mu*(data$topography == "temporal") + pari_mu*(data$topography == "parietal") + 
  occi_mu*(data$topography == "occipital") + slope*data$x + u[as.numeric(data$subject)] + e 

# Change the variable order
data <- select(data, datapoints, topography, subject, x, y) %>%
  arrange(subject)
```
