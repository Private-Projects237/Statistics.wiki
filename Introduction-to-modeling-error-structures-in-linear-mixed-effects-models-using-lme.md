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

For this section, we will be introducing **heterogenous compound symmetry**. This is a case where we suspect that the variance of the within-group factor differs across levels after accounting for the fixed and random effects. For example, in our simulated EEG data this could mean that for some of the topographical regions there is a lot more variance or noise in one of the levels compared to another. However, this is not always the case, while we may see differences in the raw data we need to be mindful that here we care more about whether these differences remain after fitting a model, thus the emphasis here is always on the **conditional residuals**. Anyway, in these cases, we can specify the model to essentially estimate the variance of each level of the factor instead of using one global estimate while keeping the correlations among them as the same value. The fact that we keep the correlations the same, which is calculated by dividing tau by itself plus the residual variance (we can think of this as a conditional ICC) is the reason why we still have 'compound symmetry' in the name. 

#### Generating a dataset

Below we added a section that essentially allows for the specification of different variances for the four topographical regions. We are specifically creating a matrix where on the diagonal the variances are different from each other and this matrix (named `Sigma_csh`) is used as an argument in the `mvrnorm()` function. This function then produces errors that for some levels of the within group factor are much farther from the mean than for others, thus creating heterogenous errors. 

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

#### Understanding our data

```
# Show first 10 rows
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

Again the data descriptions are the same, we have four data points for each subject just like before. The means appear to be different and we also see that the variances of the topographical regions appear to be different from each other. We don't necessarily know for sure if the conditional residuals will produce heterogenous variances across the levels of topography just by looking at the raw correlations but it does seems likely considering that the variance for occipital is almost 3 times larger than that for parietal. Additionally with the correlation matrix we see that these regions are pretty moderately correlated with each other. 

| Data Descriptives | Within Factor Cov and Cor |
|-------------------|---------------------------|
| <img width="440" height="402" alt="Screenshot 2026-02-23 at 3 01 12 PM" src="https://github.com/user-attachments/assets/31765a7f-e382-438e-b9ec-ebb49617bf5c" /> | <img width="330" height="343" alt="Screenshot 2026-02-23 at 3 01 44 PM" src="https://github.com/user-attachments/assets/45ed4b30-91d6-4b5b-8860-e0d8aef337bc" /> |


#### Fitting a full model (Compound Symmetry)

```
# Fit a full model effects model (compound symmetric)
full_lme <- lme(fixed = y ~ topography + x,
                random = ~ 1 | subject,
                data = data)

# View the conditional ICC
performance::icc(full_lme)

# View the model summary
summary(full_lme)
```

Below we see the model output- we see that the standard deviation for the random intercepts is 10.6 while for the residuals it is 13.1. Overall this shows that a lot of the variability in the data is due to person effects, and this is evident with the conditional ICC being 0.305 - 0.395

| Model Output |
|--------------|
| <img width="497" height="459" alt="Screenshot 2026-02-23 at 4 32 52 PM" src="https://github.com/user-attachments/assets/0ab69a98-acba-4aa9-a8f8-c84dd81fce95" /> |

#### The V Matrix, R Matrix and the Conditional Residual Correlations within Topography

```
# Print the V and R matrix
getVarCov(full_lme, type = "marginal"); round(cov2cor(getVarCov(full_lme, type = "marginal")[[1]]),3)
getVarCov(full_lme, type = "conditional"); cov2cor(getVarCov(full_lme, type = "conditional")[[1]])

# Produce the conditional residual correlations between topography
cond_resid <- full_lme$residuals[,2]
cond_resid_matrix <- matrix(cond_resid, nrow = n_subj, ncol = 4, byrow = TRUE)
(top_res_cov <- round(cov(cond_resid_matrix), 3))
(top_res_cor <- round(cor(cond_resid_matrix), 3))

# Average pairwise correlations between topographies residuals
mean(top_res_cov[upper.tri(top_res_cov)])
```

Since we did not explicitly model the error structure, by default the model uses compound symmetric error structure. Or in a more accurate way, from the random intercepts variance the error structure appears to be mathematically the same as if it were specifically modeled using compound symmetry. Like before we see that within the V-matrix we have the residual variance (includes tau within it) on the diagonal and tau off the diagonal. In the correlation table, we see that the off diagonal correlation is the same as the conditional ICC. For the R matrix, we see that the variances for each level of topography was modeled the same with the value 172.89. 

Lastly, if we were to extract the conditional residuals from the model and generate a variance-covariance matrix, that the residuals obviously differ in the variance for topography. So this would be a clear sign that the compound symmetry error structure was not modeled correctly. 


| V-Matrix | R-Matrix | Conditional Residuals Cov and Cor |
|----------|----------|-----------------------------------|
| <img width="408" height="233" alt="Screenshot 2026-02-23 at 4 56 45 PM" src="https://github.com/user-attachments/assets/b34f69d9-eaf2-425b-b359-0b3b9985a2b6" /> | <img width="408" height="233" alt="Screenshot 2026-02-23 at 4 56 59 PM" src="https://github.com/user-attachments/assets/ee07ae8b-a1cd-4ebf-970d-3a234ca7ed39" /> | <img width="298" height="326" alt="Screenshot 2026-02-23 at 5 03 37 PM" src="https://github.com/user-attachments/assets/13b86e74-c83a-4fd2-badb-1ac07a140a64" /> |

#### Fitting a full model (Heterogenous Compound Symmetry)

This is where we introduce code that tells the model to estimate different variances for each level within topography. We do this with the `varIdent()` function where we specify what the within-group factor is (topography). This information goes into the 'weights' argument in `lme()`. There is also a commented out code for the 'correlation' argument which we will use in the subsequent sections. 

```
# Generate a heterogenous compound symmetry model
full_lme_hcs <- lme(fixed = y ~ topography + x,
                    random = ~1 | subject,
                    weights = varIdent(form = ~1 | topography),
                    #correlation = corCompSymm(form = ~1 | subject),
                    data = data)

# View the conditional ICC
performance::icc(full_lme_hcs)

# View the model summary
summary(full_lme_hcs)

```

Below we did not use the `summary()` function to save space but there is still very good information that is given to use from the model output. We will ignore the fixed effects because that is not important right now and focus just on the variance estimates. For starters, we see the overall variance estimate for the random intercepts (11.49672^2) and for the residuals (8.87874^2). However, we can go even deeper and look at the information provided in the variance function section. This part is telling us the ratio of the estimated variance for each level of topography compared to a reference (frontal). So frontal/frontal is going to be 1, and then the additional estimates tell us how the variance of that level compares to frontal. So we see that the variance in parietal is smaller than frontal but the variance in occipital is much larger.

| Model Output |
|--------------|
| <img width="479" height="438" alt="Screenshot 2026-02-23 at 5 20 21 PM" src="https://github.com/user-attachments/assets/f803a4ce-addd-43c6-a473-575021e6a531" /> |



#### The V Matrix, R Matrix and the Conditional Residual Correlations within Topography

```
# Print the V and R matrix
getVarCov(full_lme_hcs, type = "marginal"); round(cov2cor(getVarCov(full_lme_hcs, type = "marginal")[[1]]),3)
getVarCov(full_lme_hcs, type = "conditional"); cov2cor(getVarCov(full_lme_hcs, type = "conditional")[[1]])

# Produce the conditional residual correlations between topography
cond_resid <- full_lme_hcs$residuals[,2]
cond_resid_matrix <- matrix(cond_resid, nrow = n_subj, ncol = 4, byrow = TRUE)
(top_res_cov <- round(cov(cond_resid_matrix), 3))
(top_res_cor <- round(cor(cond_resid_matrix), 3))

# Average pairwise correlations between topographies residuals
mean(top_res_cov[upper.tri(top_res_cov)])
mean(top_res_cor[upper.tri(top_res_cor)])
```

Now let's use this information to better understand what the variance ratios shown in the model output represent. First we see that for the V-matrix, that we no longer have a homogenous variance for each of the levels of topography. Additionally, watch what happens when we divide three of the topographical region variances by that of the frontal: 306.24/ 211.01 = 1.4513; 163.44 / 211.01 = 0.774; 528.83 / 211.01 = 2.506. Notice that they are very similar to the ratios produced by the model output! Additionally, the V-matrix variance-covariance shows the same covariance across the topography regions, which is literally tau. However when we calculate the correlations for the V-matrix, the correlations appear to be different from each other! This is because the variances differ but these correlations are not separate estimates, it is still just one estimate derived from the tau. When looking at the R-matrix, we can get the exact estimates that were used to model the variances across the levels of topography. Trying to calculate ratios using these values will not produce the same ones from the model output. For the **conditional residuals**, we see that overall there is a slight negative average correlation among the levels of the within-group factor. Additionally, we also see that the variances for the conditional residuals are not homogenous, but that should raise some flags because they technically should be. If we are specifying the model to generate estimates for residual variance of topography, but the conditional residuals are still showing heterogenous variances, then is the model even working?


| V-Matrix | R-Matrix | Conditional Residuals Cov and Cor |
|----------|----------|-----------------------------------|
| <img width="408" height="233" alt="Screenshot 2026-02-23 at 4 56 45 PM" src="https://github.com/user-attachments/assets/b34f69d9-eaf2-425b-b359-0b3b9985a2b6" /> | <img width="408" height="233" alt="Screenshot 2026-02-23 at 4 56 59 PM" src="https://github.com/user-attachments/assets/ee07ae8b-a1cd-4ebf-970d-3a234ca7ed39" /> | <img width="298" height="326" alt="Screenshot 2026-02-23 at 5 03 37 PM" src="https://github.com/user-attachments/assets/13b86e74-c83a-4fd2-badb-1ac07a140a64" /> |


#### Introduction to Pearson Correlations Plus Model Comparison

```
# Pearson Correlations
p_res_cs <- residuals(full_lme, type = "pearson")# Now make the matrix and look at cov/cor
std_matrix_cs <- matrix(p_res_cs, nrow = n_subj, ncol = 4, byrow = TRUE)
round(cov(std_matrix_cs), 3)

p_res_hcs <- residuals(full_lme_hcs, type = "pearson")# Now make the matrix and look at cov/cor
std_matrix_hcs <- matrix(p_res_hcs, nrow = n_subj, ncol = 4, byrow = TRUE)
round(cov(std_matrix_hcs), 3)

# Model Comparison
anova(full_lme, full_lme_hcs)
```

Here we will be introducing a new type of residual called a **Pearson residual**. These are essentially residuals that have been divided (or normalized) by their corresponding expected standard deviation (square root of the variance). In other words, they take into account the modeled error structure! Below we show the variances of each level of topography calculated from Pearson residuals. We can see this in the variance-covariance of topography between the compound symmetry (top) and heterogenous compound symmetry models (bottom). Starting with the former, we see that there are differences in the variance (e.g., 0.324 - 1.579), however when we look at the latter, the variances are much more homogenous (e.g., 0.466 - 0.956) in comparison. 

We can also use the `anova()` function to compare how good the heterogenous compound symmetric model is compared to the regular compound symmetric one. This function is great because it reports several fit statistics between the model and also tells us how many parameters were estimated by each model. Thus, the heterogenous model estimated 3 more parameters than the compound symmetric, this makes sense, it allowed for four variance estimates while the latter only allowed for one (4 - 1 = 3). The comparison test being used is the likelihood ratio test, and we see that the test is significant. This means that after accounting for the three additional estimated parameters in the model, overall the complex model significantly explains more of the variance than the simpler model. 

| Topography Pearson Residual Covariance |
|----------------------------------------|
| <img width="262" height="280" alt="Screenshot 2026-02-23 at 6 36 42 PM" src="https://github.com/user-attachments/assets/de66eaea-21bf-4a20-999a-f76bc64cbee0" /> |


# Part 3: Correlation Only Unstructured


```
# Creating a model with correlated residuals
empty_lme_cor_res <- lme(y ~ topography + x,
                     random = ~1 | subject,
                     #weights = varIdent(form = ~1 | topography),
                     correlation = corSymm(form = ~1 | subject),
                     data = data)
```

# Part 4: Fully Unstructured Residuals

```
# Unstructured
empty_lme_cor_un <- lme(y ~ topography + x,
                         random = ~1 | subject,
                         weights = varIdent(form = ~1 | topography),
                         correlation = corSymm(form = ~1 | subject),
                         data = data)
```