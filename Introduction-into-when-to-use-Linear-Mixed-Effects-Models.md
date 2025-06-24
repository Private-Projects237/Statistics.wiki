# Overview
This wikipage will be detailing the usage of using linear mixed effects model. The goal is to keep things simple and just focus on different ways that **random effects can be specified**. We will not dive deeply into post hoc tests of fixed effects and only continuous outcomes will be used for this page. For non continuous outcomes, a generalized linear mixed effects model approach will need to be used which can be found elsewhere in the main wiki hub. We will be relying on the `lmer()` function from the 'lme4' package and also loading in the 'lmerTest' package to produce significance testing of the fixed effects. 

There are many reasons why we would want to run these types of models. One is that we **suspect there is an effect of the cluster (k) the data is nested into**. We will be covering this topic in detail, including **unmeasured confounders**. Additionally, it is important to mention that running mixed models separates variance of the outcome into level-1 and level-2 components, both of which specific factors may explain variance from. Thus, there are also level-1 and level-2 factors to be mindful of. 

# Example 1: Depression, Sex and Anxiety (Random Intercept- Level 1 Predictors)
Here we will be generating dummy data to test anxiety regressed on depression and sex. For this data we will give it context, this is information obtained from 5000 patients within one clinic over the past 10 years. Across this time period, patients were screened for their anxiety and depression on their first visit to the clinic- this is the data we will analyze. The screening was done by a trained therapist, and each therapist (there are/were 100 of them) screened 50 patients. 

Therefore, we technically have **nested data**, where patients scores are nested within the therapist that did their screening. However, this is a case where I would argue that nesting should not really matter. Why should it not matter? Well because mixed-models are typically done to assess whether the cluster or group that subjects or observations are nested within, have some type of effect on them. In this context, this would mean that patients who had their anxiety measured (outcome variable) within the same therapist, would have anxiety scores that are more correlated with each other than members outside of that cluster. This is extremely unlikely, especially since therapist are engaging in a standardized procedure. Regardless we are going to run a mixed-effects model to showcase this. 

#### Data Generation
```
# Load required packages
library(tidyverse)
library(psych)
library(lme4)
library(lmerTest) # For p-values
library(performance)
library(ggplot2)
library(sjPlot) # plot_model
library(parameters) # standardize_parameters

# Set seed for reproducibility
set.seed(123)

# Set population parameters
b0 = 45
b1 =  3 
b2 =  10
tau = 1
sig = 8

# Set sample size
k = 100 # cluster group (therapists)
n = 50 # sample within cluster (clients)
N = k * n # total row length

# Generate IDs
k_id <- rep(1:k, each = n)
N_id <- 1:N

# Fixed effects predictors
x1 <- rnorm(N, mean = 5, sd = 2) # Depression level
x2 <- rbinom(N, 1, 0.5) # Sex

# Random intercept for cluster group
k_effect <- rep(rnorm(k, 0, sd = tau), each = n)

# Generate the outcome
y <- b0 + b1 * x1 + b2 * x2 + k_effect + rnorm(N, 0, sd = sig)
  
# Create a dataframe
dat <- data.frame(
  k_id,
  N_id,
  x1,
  x2,
  k_effect,
  y
)

# descriptives
describe(dat)
round(cov(dplyr::select(dat, x1, y)), 2)
round(cor(dplyr::select(dat, x1, y)), 2) 

# Correlations between sex
by(dat, dat$x2, function(x) cor(x$x1, x$y, method = "pearson"))
aggregate(dat$y ~ dat$x2, data = dat, FUN = function(x) c(mean = mean(x), sd = sd(x)))
aggregate(dat$x1 ~ dat$x2, data = dat, FUN = function(x) c(mean = mean(x), sd = sd(x)))
```
#### Fitting the mixed model
```
# Fitting an empty and regular model
mod_empty <- lmer(y ~ 1 + (1 | k_id), data = dat)
mod_mixed <- lmer(y ~  x1 + x2 + (1 | k_id), data = dat)
```
#### Model Output
```
# Print out model summary
summary(mod_mixed)

# Extract parameter information
performance::icc(mod_empty) # ICC
fixef(mod_mixed) # fixed effects
VarCorr(mod_mixed) # random effects
r2(mod_mixed)
ranef(mod_mixed)$k_id[1:20,] # Estimated random intercept for each k cluster

# plot the random effects
plot_model(mod_mixed, type = "re") + theme_classic()

# Run a model with standardized betas
data_std <- dat %>% mutate(across(c(x1, x2, y), scale))
mod_mixed_std <- update(mod_mixed, data = data_std)
round(fixef(mod_mixed_std),2)
standardize_parameters(mod_mixed) # or this function works too sometimes (I don't think it works with multiple outcomes)
```

Below we have the summary output of a model for data that we simulates. We generated data for 100 clusters (k = therapist), each containing data for 50 observations (n = patients with anxiety), thus the dataset contained 5000 rows (N = total observation number). We are basically testing whether anxiety is related to depression and subject's sex after controlling for each other's effects. Additionally, we are also controlling for the effect of cluster (k), if such a thing exists. In this context, k would be an effect that is attributed to the therapist that did the screener on the patients. We can write out the formula to this model below:
```math
Y_{ij} = \gamma_{00} + \gamma_{10}X_{1ij} + \gamma_{20}X_{2ij} + u_{0j} + r_{ij}
```
Where:
- $`Y_{ij}`$ = The observed anxiety score for patient *i* screened by therapist *j*
- $`\gamma_{00}`$ = The y-intercept, or the expected anxiety score for a male who scored 0 in depression
- $`\gamma_{10}`$ = The slope representing the expected change in anxiety for a 1 unit increase in depression
- $`\gamma_{20}`$ = The effect of being female on anxiety score
- $`u_{0j}`$ = The effect of the therapist on anxiety score (high effect means anxiety tends to correlate among patients screened by the same therapist)
- $`r_{ij}`$ = The difference between the observed values for anxiety and the predicted values of the model including fixed effects and influence of therapist (level -2 random effect)

So we see that we have 5000 observations within our data- this does not mean that the number corresponds to **unique** observations for all variables. For k_id there are only 100 observations. For x1, which is our depression predictor, we see that there is a mean of 5 and the min and max ranges are -1.27 and 11.89 respectively. This does not make sense but we do not care that much about that aspect. The second predictor is group so we see that min and max are 0 and 1 as expected. What is interesting is that we did introduce the effect of k cluster into the dataset we see that it is small (-0.15) and tat it ranges from -3.06 to 1.80, which is minimal. The outcome (y) is our measure of anxiety and here it ranges from 26.79 to 105.92, thus an effect of k ranging from -3.06 to 1.80 on the outcome really will do barely nothing. 

For variability we see that the outcome is much more variable than the predictor x1, this is not very meaningful information since these scores were obtained using different units. What does matter is their correlation of 0.54, which is pretty good. This means that 0.54$`^2`$ = 30% of the variance in anxiety is directly explained by depression alone. 

It is also good to look for group differences between the outcome and the other predictors. Here we can see that the correlation between anxiety and depression is the same between sex. Additionally we see that there is likely a sex effect on the outcome (anxiety) but not on the predictor (depression)- this is based to how the data were simulated. 

| Data Description | Covariance | Correlation | Group Differences |
|------------------|------------|-------------|-------------------|
| ![Screenshot 2025-06-24 at 4 53 27 PM](https://github.com/user-attachments/assets/58a9b0a4-7ed3-41f9-966e-d6d4738edbae) | ![Screenshot 2025-06-24 at 4 53 54 PM](https://github.com/user-attachments/assets/0322ac07-fb8e-44c9-b25d-e0e64869f1a6) | ![Screenshot 2025-06-24 at 4 54 06 PM](https://github.com/user-attachments/assets/378425a9-1822-4cf7-a919-745dc45bcda6) | ![Screenshot 2025-06-24 at 5 13 13 PM](https://github.com/user-attachments/assets/b86b228b-b231-4a43-bd4c-7ced32fc4ac2) |

Okay so now that we have descriptives out of the way, we can start to closely inspect our model output. We start by verifying that the model recognized 100 therapist, which it did based on the 'Number of obs:' it reported. We then see the 'Random effects', where we can see the standard deviation for the therapist and for error (both are random effects). We see that the standard deviations are the same to what we programmed- so that's good, and this shows that a lot of the error for anxiety is being attributed to the individual level and not the therapist level. For the fixed effects, it is kinda hard to tell by the y-intercept is 44.6, x1 is 3 and x2 is 10, which is also what we programmed. We see that both predictors are significant, with very small standard errors, which was to be expected considering the sample size. 

In the extracted information, we can obtain the intraclass correlation coefficient (icc)- this value tells us how an average of how correlated anxiety is within the therapist cluster- this value is very small indicating that therapist had barely no effect in this regard. We can also extract the fixed effects and random effects using `fixef()` and `VarCorr()` respectively. We can obtain how much of the outcome is explained by the model, which is an $R^2$ or 0.493, produced to us with the `r2()` function. Interestingly, we can extract the k effect for each cluster with the `ranef()` function. This correlates with the effects we programmed but there is some deviation. 

Lastly, we can produce produced **standardized beta coefficients** either (recommended but a bit more work) scaling the continuous predictors and outcomes in your data and rerunning the model (use the `updated()` function) or use the `standardized_parameters` function from the 'parameters' package. However, this function fails to work if there are more than two outcome variables in the model.  

| Model Summary | Extracted Information |
|---------------|-----------------------|
| ![Screenshot 2025-06-24 at 4 30 19 PM](https://github.com/user-attachments/assets/ea29f852-4fdb-4b7a-b828-0752572fd547) |  ![Screenshot 2025-06-24 at 4 31 14 PM](https://github.com/user-attachments/assets/56679dd2-7d67-43da-9bff-a409a0d99749) |

# Example 2: Depression, Sex and Anxiety (Random Intercept- Unmeasured Confounder)


