# Overview
The goal of this guide is to cover different ways to model error structures in linear mixed effects models. By default, these types of models use **compound symmetry** when modeling the errors which in many cases will be okay. However, there will be times where the correlations for within-group factors are not fully accounted by the random effects, thus they will need to be modeled to produce the correct fixed effects standard errors. Here we will be simulating data and explaining compound symmetry, heterogenous compound symmetry, unstructured correlation structure, and fully unstructured residuals. You must already have some familiarity with the V and R matrix for this guide to make sense. For a review, please visit: [Introduction to linear mixed effects models using lme](https://github.com/Private-Projects237/Statistics/wiki/Introduction-to-linear-mixed-effects-models-using-lme). Anyway to model residual structures we must use the `lme()` function from the 'nlme' package since this is not possible to do using `lmer()` from the 'lme4' package. 

# Part 1: Compound Symmetric Errors

When it comes to modeling the error structure, what we are essentially trying to understand is the relationship between levels of a **within-group structure**. For context, let's say we have EEG data from 30 participants. Each participant has four datapoints, which are a measure of brain electrical activity at four locations (frontal, temporal, parietal, occipital). We will expect these datapoints to be correlated with each other because they are all measurements coming from the same person, thus they each have the same person's effect embedded within them. With a mixed-effects model, we can essentially estimate just how much these data points are influenced from the person's effect and isolate that information into the random intercepts. Thus, if we were to correlate the levels of the within-group structure (topography) after accounting for the person effect embedded in the random intercepts, in other words, if we were to correlate the residuals from the R matrix, we would expect the correlations to be near zero. 

This is the assumption made by modeling the error structure as **compound symmetric**, which is the default for mixed-effects models. Because we expect the correlations between data points within topography to be due mostly to person effects, after it is controlled for we do not expect for there to be non-zero correlations left. In addition, we would also expect the variance of the levels of the within-group factor to be similar to each other. This is by far the simplest error structure to model and it only requires one parameter estimate. With that parameter estimate, it is able to derive the global variance for each level of the factor and the correlation among the levels of the factor. For more information on this, please visit: [What is compound symmetry in plain english?](https://stats.stackexchange.com/questions/15102/what-is-compound-symmetry-in-plain-english) But in essence the mixed-effects model is estimating tau (person or group level variance) and the residual variance. The residual variance is an estimate for variance that each level of the factor is expected to have while the person related effect causing the initial correlation is tau. So the estimate of the variance for each level (they are identical) will be within the R matrix while the estimated correlation among the levels controlled by the random intercepts will be in the off-diagonals in the V-matrix. 

A lot of information is being stated here, so the obvious question is why does this matter? Basically, specifying your errors correctly results in more accurate standard errors for the fixed effects in the model. Thus, taking time to know what the default of the model is doing is good so then in upcoming sections we can add more complexity to it. 

#### Generating a dataset

Below we are generating a dataset where the outcome if EEG activity for 50 subjects for four topographical regions. Parameters were specified for the fixed effects, the random intercepts, and the residuals. While not very informative now, the `mvrnorm()` is what allows us to generate complex residual structures, thus we are introducing it here to later build on this code template. The fixed effects are four means, each representing the expected EEG activity for the four brain regions, with the intercept representing the activity in the frontal region of the brain. There is another fixed effect, let's say it is a score on some cognitive assessment, and that has also been used to generate the outcome. Then there are two distribution estimates, one for the random intercepts and another for the residuals. 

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

#### Investigating the V and R matrix

```
# Produce the V and R-Matrix
getVarCov(empty_lme, type = "marginal"); round(cov2cor(getVarCov(empty_lme, type = "marginal")[[1]]),3)
getVarCov(empty_lme, type = "conditional"); cov2cor(getVarCov(empty_lme, type = "conditional")[[1]])
```

| V-matrix | R-matrix |
|----------|----------|
| <img width="409" height="246" alt="Screenshot 2026-02-22 at 10 05 57 PM" src="https://github.com/user-attachments/assets/8d500da9-f198-4eee-934e-6622e4dfea73" /> | <img width="404" height="246" alt="Screenshot 2026-02-22 at 10 06 15 PM" src="https://github.com/user-attachments/assets/1e8a88db-b3f9-47e5-bc4b-ebf5e5323412" /> |