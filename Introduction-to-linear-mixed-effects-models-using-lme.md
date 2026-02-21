# Overview
In this guide, we will be simulating data to demonstrate how linear mixed-effects models work. They are essentially used when you have a dataset with non-independent observations, such as multiple data points from the same person (these responses are correlated since they come from the same respondent). These models are complex for a variety of reasons. For example, the main function of these models is to separate the variance of the outcome into between and within groups (or persons) sources of variation. In other words, in a repeated measurement like experiment, the model will tell us how much of the outcome variance is explained from observations being correlated with each other within a group structure (between-group variance) and how much is not (residuals). The variances are essentially being **estimated** by the model, thus they will not fully add up to the raw variance of the outcome (but it should be close, especially with larger samples). To calculate this between-group variance, a factor in the data needs to be modeled randomly, such that data points within the level of that factor are used to calculate a random intercept. The variance of the random intercepts should generate the variance of the between group source of variation, but almost always this never occurs since random intercepts include a correction like factor that pulls the value of the random intercept closer to the overall grand mean of the outcome (essentially **shrinking** them). Regardless of these complexities, we will be showing several examples of mixed-effects models and showcasing how to extract and interpret the variance components, both for the random effects and the residuals. Additionally, we decided to explore this using the `lme()` function from the 'nlme' package rather than the `lmer()` function from the 'lme4' package since the former allows us to specify error structures, which will be important for later. 

# Part 1: Understanding Different Aspects of an Empty Model

We will first start by specifying an **empty model**. This is important because it will help us get familiar with the variance structure of the model, which we can later build on by introducing fixed effects or complex error structures. To begin, the formula for a  linear mixed-effects model is:


```math
\mathbf{y} = \mathbf{X}\boldsymbol{\beta} + \mathbf{Z}\mathbf{u} + \boldsymbol{\varepsilon}
```
```math
\mathbf{u} \sim \mathcal{N}(\mathbf{0}, \mathbf{G})
```
```math
\boldsymbol{\varepsilon} \sim \mathcal{N}(\mathbf{0}, \mathbf{R})
```

Basically what this is saying is that our outcome of interest can be separated into different components, such as a component for the fixed effects, one for the random effects, and the last one for the residuals. Important note, statisticians consider residuals as a random effect as well but for simplicity this guide will only refer to random intercepts or slopes as random effects. In an empty model, the fixed effect is just the **intercept**, which is the sample mean of the data (kinda- technically it is just so ever slightly different). However, we are much more interested in the variances of both the random intercepts and the residuals instead, which when summed should be very close to the variance of the outcome. Let's investigate this now with some simulated data.

When simulating the model, we specify exactly what values we would like to see for the overall intercept (true_mu), the standard deviation of the random intercepts (true_sigma_u) and for the residuals (true_sigma). Additionally we also introduced an effect from a continuous covariate but we will not be modeling the fixed slope in this example. Since we specified an extremely large sample size, the empty model should be able to recover the parameters we set during the data simulation. 


### Generating the data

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
slope <- 4
true_sigma_u <- 5  # random intercept SD
true_sigma <- 10  # residual SD

# Create the data frame (long format)
data <- expand.grid(subject = factor(1:n_subj), 
                    timepoints     = 1:n_obs) 

# Create an x variable
data$x <- rnorm(n = nrow(data), mean = 0, sd = 1)

# Simulate the random intercepts (one per subject)
u <- rnorm(n_subj, mean = 0, sd = true_sigma_u)

# Simulate the error (fully random)
e <- rnorm(nrow(data), mean = 0, sd = true_sigma)

# Simulate the outcome: y = mu + pred + u_subject + e
data$y <- true_mu + slope*data$x + u[as.numeric(data$subject)] + e 

# Change the variable order
data <- select(data, timepoints, subject, x, y) %>%
  arrange(subject)
```

### Understanding our Data

It is common practice to visualize your data using scatter plots, bar graphs or histograms. Unfortunately, our data is too big to plot the information in a way that is comprehensive. Thus, instead we can understand our data by partitioning our data in different ways then calculating frequencies and correlations. 

```
# Look at the raw data
head(data, 10)

# Number of data points 
length(unique(data$subject))
length(unique(data$timepoints))
nrow(data)

# Get the correlation between the predictor and outcome
cor(data$x, data$y)

# Get the correlations between subjects
cor_subjects <- matrix(data$y, nrow = 185, ncol = 2000) %>%
  cor() %>%
  round(2)

# Get the correlations between time points
cor_timepoints <- matrix(data$y, nrow = 2000, ncol = 185, byrow = TRUE) %>%
  cor() %>%
  round(2)

# Get the dimensions of the correlation matrices
dim(cor_subjects)
dim(cor_timepoints)

# Visualize correlation between time points
cor_subjects[1:8, 1:8]
cor_timepoints[1:8, 1:8]

# Get the off diagonal correlation means
mean(cor_subjects[upper.tri(cor_subjects)])
mean(cor_timepoints[upper.tri(cor_timepoints)]) # This is actually the ICC ;)
```

Our dataset has four variables, `timepoints`, `subject`, `x` and `y`. We can see that we have multiple data points from the same subject, thus this violates the assumption of independent datapoints and thus we will need to account for that using a mixed-effects model. From counting the number unique levels for `timepoints` and `subject`, we can see we have a dataset with 2000 subjects and each one has 185 timepoints of data. So if we multiply the number of subjects with the number of time points they have, this will give us 2000 * 185 = 370,000 observations (rows). 

Next, while not present below the correlation between `x` and `y` is 0.34, which shows evidence for a relationship between these variables and will very likely result in a significant fixed effect slope when specified into the model. 

| Frequency of Sub Groups |
|-------------------------|
| <img width="376" height="380" alt="Screenshot 2026-02-19 at 6 32 25 PM" src="https://github.com/user-attachments/assets/06d25079-88be-4514-a2fb-4923a6648a27" /> |

Now let's look at something different. So in this specific context, the 185 observations essentially represent the subject's standardized score on some test within the same conditions. In other words, if I were to take the 185 observations for only one person, their score will be a mixture of the effect of that person plus errors, nothing else (this will never be true in real data). Therefore with this logic, since we know the data from one person for each timepoint will be correlated, then that means if we were to correlation the information for all subjects between timepoints, we should expect non zero correlations due to the person effects. And in contrast, we expect people to in essence be independent of each other, in other words person A's performance should not have any effect on person's B performance. Thus if we were to correlation all scores between subjects, we would expect near zero correlations. Below we can visualize some of the off-diagonal pairwise correlations for timepoints and subjects respectively. Additionally we can a cool trick where with code we are able to obtain an average of non-diagonal pairwise correlations to simplify the output. We see that for correlations between subjects this average is essentially zero while correlations between timepoints is 0.175, this value will be important for later. 

| Correlations Between Subjects | Correlation Between Timepoints |
|-------------------------------|--------------------------------|
| <img width="423" height="228" alt="Screenshot 2026-02-19 at 6 53 45 PM" src="https://github.com/user-attachments/assets/a51c3071-d209-4f79-bdd2-b2218e717ed3" /> | <img width="396" height="228" alt="Screenshot 2026-02-19 at 6 54 03 PM" src="https://github.com/user-attachments/assets/1d8d631a-d926-4182-8f41-fd15355e7962" /> |

### Specifying the Model

We fit the model using the `lme()` function and for this code to run, we need to mention the fixed and random effects in separate arguments. 

```
# Fitting the model
model <- lme(y ~ 1,                     # fixed part: just the intercept
             random = ~ 1 | subject,    # random intercept per subject
             data = data)
```

The model summary gives us a lot of useful information. For example, we can see a section for the **random effects** and another for the **fixed effects**. Notice that the model produces the standard deviation for the random intercepts and the residuals and that these values very closely match the ones we specified during the data generation (5 and 10 respectively). Similarly we see that the intercept for the fixed effects, which in an empty model is the mean of the outcome, is also very close to the value we specified during data simulation. Thus we see the model did a very good job recovering the true parameters used for data generation. Lastly, while not explicitly mentioned in the model summary output, this empty mixed-effects model estimated three parameters which are: the intercept estimate, the random intercept variance estimate (standard deviation), and the residual variance estimate (standard deviation), with the latter using **compound symmetry** as default.

Another interesting detail is the intraclass correlation coefficient (ICC). This is essentially a proportion (can only be calculated meaningfully in an empty model) that shows how much of the variance is attributed to the between-group structure. We can obtain this value using the `icc()` function from the performance package or divide the variance of the random intercepts by the variance of the random intercepts plus the random of the residuals, and what we get is 4.960503^2 /(4.960503^2 + 10.771713^2) = 0.174966, which is the same as the average off-diagonal correlation between the time points! 

| Model Summary |
|---------------|
| <img width="553" height="397" alt="Screenshot 2026-02-19 at 11 13 20 PM" src="https://github.com/user-attachments/assets/199115ee-3bf3-4b66-abc0-775d379893fc" /> |


### Summing the Variance Estimates

Next, let's discuss the variances more in depth. In an empty model there are two variances that are estimated, one for the random intercepts and one for the residuals. As we mentioned, the variance of the outcome is essentially split into a between-group portion which is due to the random intercepts and a within-group portion that is not explained by the random intercepts which goes into the residuals. Therefore, we should be able to recreate the raw variance of the outcome by taking the sum of both variance estimates, and we see below that we get very close to doing so!

```
# Recreating outcome variance with the sum of estimated variances
VarCorr(model)
var(data$y)
as.numeric(VarCorr(model)[[1]]) + as.numeric(VarCorr(model)[[2]])
```

The variance of the outcome is 140.6242 and we see that the sum of the variance estimates is 140.6364, which is very close! It is not the same because the model is generating an estimate (well two estimates that were summed together), not reproducing the raw outcome variance. 

| Outcome Variance Partitioned |
|------------------------------|
| <img width="285" height="188" alt="Screenshot 2026-02-19 at 11 18 24 PM" src="https://github.com/user-attachments/assets/d39791cd-860a-4865-a904-8dbbca4f196b" /> |


### Calculating the Variances (Random Effects and Residuals) Using Model Elements

Another thing we can do is investigate how the model elements relate back to the two variance estimates. What do we mean by this? Well we can use functions to extract the random intercept values for each level of the grouping factor that was modeled as random. These random intercepts are known as best linear unbiased predictors (BLUPs) or as conditional modes of the random effects. They are called this because these random intercepts are not equal to the sample mean of the grouping factor, instead it will be a value that is **shrunk** in the direction towards the overall mean as a function of how many observations there are for that level. Thus, if we were to take the variance of these random intercepts, in most cases it will underestimate the variance of the random effects produced by the model. We can see this take place in our data but the differences are negligible. In smaller datasets, however, it becomes much more apparent. 

```
# Calculating the estimated variances from the elements
VarCorr(model)
var(ranef(model))
var(resid(model))
```

Thus below we see that when we try to recreate the variance estimates from the model elements, we get very close! 

| Variances Calculated from Model Elements |
|------------------------------------------|
| <img width="254" height="190" alt="Screenshot 2026-02-19 at 11 48 17 PM" src="https://github.com/user-attachments/assets/5ac64d2e-07ce-465c-ac91-db173bff6dc2" /> |

### Understanding Different Variance Matrices (G, R, V)

There are different types of variance-covariance matrices that we need to be familiar with. The first one does not really have a name (to the best of my knowledge) but it is the variance-covariance matrix of the fixed effects in the model. We can obtain this information using the `vcov()` function. Since we only have on fixed effect in the model, the intercept, we only have one value in our matrix and that represents the standard error of the fixed intercept squared (aka the variance). Next is the **G matrix**, which is the variance-covariance matrix of the random effects. In an empty model we only estimate the variance of the random intercepts, thus this matrix also produces one value. In other model where we have multiple factors modeled as random or introduce random slopes, their G matrix will look like a matrix rather than a scalar like in our model. Next is the **R matrix** and this matrix dimensions is the size as the number of levels there are for this **within-group factor**. In our dataset, the within-group factor is timepoint, which has 185 levels, thus the R matrix will have 185 x 185 dimensions (this was confirmed using the `dim()` function). For practical reasons were are only showing the first 16 values of this matrix. Lastly, we have the **V matrix**, which is essentially the G matrix and R matrix summed together. Thus, the off-diagonals will represent **tau** or the variance of the random intercepts and on the diagonal is the sum of the variance of the random intercepts with the variance of the residuals. Therefore, dividing the value in the off diagonal by the value on the diagonal will produce the ICC (e.g., 24.60659 / 140.63639 = 0.174966).  

```
# Printing out the different variance matrices
vcov(model) # Variance-Covariance of the fixed effects
getVarCov(model, type = "random.effects") # G matrix (Random Effects)
getVarCov(model, type = "conditional")[[1]][1:4, 1:4] # R matrix (Residuals)
getVarCov(model, type = "marginal")[[1]][1:4, 1:4] # V matrix (Random Effects + Residual)
```

| Different Variance-Covariance Matrices |
|----------------------------------------|
| <img width="472" height="499" alt="Screenshot 2026-02-20 at 12 06 16 AM" src="https://github.com/user-attachments/assets/a3257a1f-ad2e-463e-b2c7-601df332f678" /> |


### Obtaining the Fitted Values (Marginal, Conditional) and Calculating Residuals (Marginal, Conditional)

When working with mixed-effects model, there are different types of **fitted values** (predicted values) that can be produced by the model. This is because the **conditional fitted values** are made up of **both** the fixed and random effects and we will demonstrate this below. On the contrary, the **marginal fitted values** just include information from the fixed effects part. We can use the `predict()` function to generate these two types of fitted values, one type that is a byproduct of only the fixed effects (marginal) and the other which is made up of the sum of the fixed and random effects (conditional). To isolate the effect only produce by the random effects, which in our model is just the random intercepts, we can use the `ranef()` function on the model. 

Once we have these fitted values we can subtract them from the original raw outcome scores, thus producing two types of residuals. The residuals derived from the fitted values that only included the fixed effects will be comprise of both the residuals and the random effects, which is known as the **marginal residuals** (V-Matrix). However, the residuals calculated by using the fitted values with the fixed and random effects will produce a vector of just the residuals known as the **conditional residuals** (R-Matrix). We are most interested in the conditional residuals since they are used to assess whether the model fits the data well (Q-Q plots, etc.)

```
# Obtaining the fitted values
data$fit_fix <- predict(model, level = 0)
data$fit_ran <- rep(ranef(model)$`(Intercept)`, each = 185)
data$fit_fix_ran <- predict(model, level = 1)
data$obs_min_fix <- data$y - data$fit_fix 
data$obs_min_fix_ran <- data$y - data$fit_fix_ran 
data$res <- model$residuals

# Print the dataset
data %>%
  mutate(across(where(is.numeric), ~ round(.x, 2)))
```

Below we have a table that justifies how the `predict()` function was able to produce the marginal and conditional fitted values and how the conditional fitted values is essentially the marginal fitted values where the random intercept (produced by `ranef()`) is added to it (e.g., 10.15 + 0.62 = 10.78). We then see how subtracting the conditional and marginal fitted values from the observed values produce two types of residuals and how they both match the output from `model$residuals`

| Showcasing Different Fitted Value and Produced Residuals |
|----------------------------------------------------------|
| <img width="887" height="384" alt="Screenshot 2026-02-20 at 1 25 18 AM" src="https://github.com/user-attachments/assets/645bb4c3-dcd7-44fa-82a9-f174ff2cdb6a" /> |

# Part 2: Understanding Different Aspects of an Empty Model With a Smaller Sample Size

In this section we are essentially running the same code that was uses above, except this time we will be using a much smaller sample size that is realistic to real world data. This time we will have 30 subjects each with 5 observations. We will use the same estimate values as we did in part 1 when simulating the data.

```
# Load in packages
library(tidyverse)
library(nlme)      # for lme()

# Set the seed
set.seed(123)

# Parameters for simulation (these are the "true" values)
n_subj <- 30
n_obs  <- 3
true_mu <- 10 # grand mean
slope <- 4
true_sigma_u <- 5  # random intercept SD
true_sigma <- 10  # residual SD

# Create the data frame (long format)
data <- expand.grid(subject = factor(1:n_subj), 
                    obs     = 1:n_obs) 

# Create an x variable
data$x <- rnorm(n = nrow(data), mean = 0, sd = 1)

# Simulate the random intercepts (one per subject)
u <- rnorm(n_subj, mean = 0, sd = true_sigma_u)

# Simulate the error (fully random)
e <- rnorm(nrow(data), mean = 0, sd = true_sigma)

# Simulate the outcome: y = mu + pred + u_subject + e
data$y <- true_mu + slope*data$x + u[as.numeric(data$subject)] + e 

# Change the variable order
data <- select(data, obs, subject, x, y) %>%
  arrange(subject)

# Look at the raw data
head(data, 10)

# Fitting the model
model <- lme(y ~ 1,                     # fixed part: just the intercept
             random = ~ 1 | subject,    # random intercept per subject
             data = data)
```

Below we have the model summary, the math showing how the outcome variance was partitioned and how the elements were used to calculate the variance estimates. Starting with the model summary, we see that overall we were able to recover the true values but with slightly less precision than we had with the much larger sample. For the outcome variance partitioned, we see that the math came out to be very close, which is good. Where it gets interesting however is what happens when we try to calculate the variance estimates from the model elements, we fully **underestimate** them and this is not a bug!

| Model Summary | Outcome Variance Partitioned | Variances Calculated from Model Elements |
|---------------|------------------------------|------------------------------------------|
| <img width="480" height="402" alt="Screenshot 2026-02-20 at 4 37 14 PM" src="https://github.com/user-attachments/assets/a2d443d6-7899-4295-b963-aab5fb5a4d9f" /> | <img width="287" height="191" alt="Screenshot 2026-02-20 at 4 37 38 PM" src="https://github.com/user-attachments/assets/2eaed306-1a95-41a1-8476-97c6d2cd0fc4" /> | <img width="287" height="191" alt="Screenshot 2026-02-20 at 4 37 58 PM" src="https://github.com/user-attachments/assets/e3542b5a-449f-472c-b43d-3a05ce27c360" /> |

#### Best Linear Unbiased Predictors (BLUBs)

So this is the portion where things start to get interesting. In the previous section we discussed what the variance of the random intercepts were, but here we are going to be showing a discrepancy that occurs when calculating the variance of the random effects from the predicted random intercept values! We will be using the `ranef()` function to get these random intercept values. The formula below will help us understand why this discrepancy occurs.  

```math
\gamma = \frac{\sigma_u^2}{\sigma_u^2 + \sigma^2/n}
``` 
such that:

```math
\mathrm{Var}(\hat{u}_i) = \gamma \times \sigma_u^2
```

So since each person had 3 observations, and we know this because in the model summary we see 90 observations from 30 groups (assuming each person had the same number of observations), we can get a feel for how that will influence the calculation of our predicted random intercepts. Basically, we see in the formula that we are taking the variance of the intercepts and diving it by the total variance (intercepts plus error). However, the residual part of the variance is divided by 'n', which is the number of observations for that subject. Thus, we can introduce our data into the formula as follows:

```math
\gamma = \frac{\sigma_u^2}{\sigma_u^2 + \sigma^2/n} = \frac{39.24293}{39.24293 + 122.50169/3} = 0.490066
``` 
such that

```math
\mathrm{Var}(\hat{u}_i) = \gamma \times \sigma_u^2 = 0.490066 \times 39.24293 = 19.23163
```

Notice how with this formula we were able to calculate the **shrinked variance** of the random intercepts that was shown in the previous section. Additionally the residuals are also calculated from these predicted random intercepts which is why that variance is also shrunk. 

Anyway, the reason for covering this section was just to demonstrate how linear mixed-effects models are in general kinda odd due to this correction factor that they have embedded within them. We have already covered this in part 1 but below we see that the random intercepts, which are shrunk versions of their within group mean, is what is being used as a sum to the fixed effects, generating marginal fitted values, which produce the conditional residuals. 

```
# Create a dataset with observed, fitted and residual values
datt <- cbind(head(data$y,10),
              rep(fixef(model),10),
              head(rep(ranef(model)$`(Intercept)`, each = 5),10),
              head(data$y,10) - head(rep(ranef(model)$`(Intercept)` + rep(fixef(model), 10), each = 5),10),
              head(resid(model),10))
row.names(datt) <- NULL
colnames(datt) <- c("Observed Score", "Grand Mean", "Random Effect", 
                    "Observed Score - (Random Effect + Grand Mean)", "Epsilon")
```

From below, we see that the output from the `ranef()` function, which produces **predicted random intercepts** that are attenuated as a function of smaller observations from subjects or groups, are still the correct values to produces fitted values in combination with the estimated fixed effect intercept that result in the residuals from the model. Therefore, the take home message is that the model produces **population variance estimates** for the random intercepts and the residuals, however, the model elements that correspond to data observations are going to be a shrunken version of the 'population elements' used to derive the variance estimates. 

| Observed Minus Fitted Values |
|------------------------------|
| <img width="790" height="232" alt="Screenshot 2026-02-21 at 4 09 03 PM" src="https://github.com/user-attachments/assets/deabc320-4a03-48ce-ada5-de6668c5b403" />  |

#### Visualizing Variance Partition on a Scatter Plot

Below we thought it would be a good idea to essentially visualize what an empty mixed effects model is doing. Here is code to essentially generate the scatterplot using the `ggplot()` function. 

```
# Create a new dataset with fitted values
data2 <- data
data2$fitted <- fitted(model)

# Extract the scalar intercept
b0 <- as.numeric(fixef(model)[1])   # fixed intercept as a scalar

# Plot the scatter plot with predicted random intecept overlaying observed values
data2 %>%
  ggplot(aes(x = subject, y = y)) +
  geom_point(size = 1, alpha = .7, shape = 23) +
  geom_hline(yintercept = b0, linetype = "dashed", color = "red") +
  geom_point(aes(y = fitted), color = "purple", alpha = .7, size = 2, shape = 21) +
  geom_segment(aes(xend = subject, y = b0, yend = fitted),
               color = "purple", alpha = .7) +
  coord_flip() +
  labs(title = "Visualizing Reduction in Residual Variance from\nPredicted Random Intercept Introduction (Empty Mixed-Effects Model)") +
  theme_clean()
```

Essentially, we can see how if we did not have random intercepts (again these are the predicted/shrunk random intercepts) that the residuals would be comprised of the difference from every data point and the intercept. However, by introducing these intercepts, the residuals are now calculated from the difference of the observed variable from the intercept they correspond to. In other words, the total residual variance was reduced (and independent of) by the difference between the predicted random intercepts from the overall fixed effects intercept. 

| Scatterplot With Predicted Random Intercepts |
|----------------------------------------------|
| <img width="788" height="585" alt="Screenshot 2026-02-15 at 1 03 09 AM" src="https://github.com/user-attachments/assets/a10aa4c4-bcab-4a6e-9ca7-5a59fbf8548c" /> |


# Part 3: Running an Empty Mixed Effect Model by Modeling Residuals with Compound Symmetry

This is where things get interesting. We can actually obtain the same results from an empty mixed effects modeling by changing the direction in our way of thinking. Above we were focused on telling the model to generate intercepts for each subject, such that data points are now subtracted by both the overall intercept and the random intercept that it is nested within, which by consequence creates a variance estimate for random intercepts and one for the residuals. Here however, we will be modeling only the residuals while not specifying random intercepts at all. We will do this by using the `gls()` function and specifying **compound symmetric errors**. In other words, we will be telling the model to only estimate the intercept, subtract all observed data points by this intercept, creating residuals but then having the model correlate the residuals nested within groups to produce a correlation estimate known as $`\rho`$ (rho).

#### Quick Glimpse as the Data

```
# Getting to know our data
head(data)
str(data)
  
# Run some correlations
cor(data$x, data$y)
within_group_cor <- round(cor(matrix(data$y, nrow = 30, ncol = 3, byrow = TRUE)),2)
between_group_cor <- round(cor(matrix(data$y, nrow = 3, ncol = 30, byrow = FALSE)),2)
within_group_cor
between_group_cor[1:5, 1:5]

# Get the off diagonal correlation means
mean(within_group_cor[upper.tri(within_group_cor)])
mean(between_group_cor[upper.tri(between_group_cor)])
```

Below we are familiarizing ourselves with the data. We see that this dataset four variables: `obs`, `subject`, `x` and `y`. Specifically, we see that there are multiple datapoints from the same subject (3 observations). Where things get interesting is when we do between and within-group correlations. Starting with the within-group correlations, we see that observation 1 and observation 2 have a correlation of 0.16, observation 2 and 3 have a correlation of 0.36 and observation 1 and 3 have a correlation of 0.21. When we take the mean of these off-diagonal correlations, we get the value 0.24333. When it comes to the between-group correlations, we see a lot more heterogeneity (-0.99 to 0.99), however, the mean off-diagonal correlation is essentially zero.

| Viewing the Data Structure | Viewing Within and Between Group Correlation Structure |
|----------------------------|--------------------------------------------------------|
| <img width="401" height="268" alt="Screenshot 2026-02-21 at 4 47 34 PM" src="https://github.com/user-attachments/assets/f3b48ed9-f053-4261-a548-bcfa59530bfd" /> | <img width="282" height="349" alt="Screenshot 2026-02-21 at 4 48 22 PM" src="https://github.com/user-attachments/assets/a9e91d5b-cf69-4e1b-ba5b-3309545abc7f" /> |

Below is the code to specify the empty model with compound symmetric correlated errors. Notice the code for the error correlation is quite long. We need to specify the 'correlation' argument and then tell it we want compound symmetric errors with the `corCompSymm()` function. Within that function, the most important part is to specify how we want the errors correlated, and that is done by introducing 'subject' telling the model to correlate the residuals only within subjects. 

```
# Fitting an empty mixed effects model using a general least square (gls) function with Compound Symmetry Residuals
model_gls <- gls(y~1, 
                data = data, 
                correlation = corCompSymm(value = 0, form = ~1 | subject, fixed = FALSE))

# Get the model summary
summary(model_gls)
```

The model summary is actually very simple. There are really only two things that we care about. The first is the intercept of the fixed effect which is 9.68757 and the second is the average correlation of residuals within subjects which is 0.2426225. Notice how this value is essentially the same as the mean off-diagonal correlation for the within-group factor!

| Model Summary |
|---------------|
| <img width="443" height="440" alt="Screenshot 2026-02-21 at 5 00 15 PM" src="https://github.com/user-attachments/assets/c2f84755-03b6-4f25-bf1d-d52eaa85f0a3" /> |

Now this is where things get interesting, technically this is not the correct order but we will pretend it is for simplicity. The model has already estimated the variance of the outcome using maximum likelihood, the same way our mixed effect model did above, and this value will be extremely close to the variance of the outcome from the sample data. If we take this variance and multiply it by the correlation of the residuals = 160.8627 * 0.2426225  = 39.24176, which is basically tau or the variance of the random intercepts!! And if we want to know what the variance of the residuals are after controlling for tau we can just 160.8627 - 39.24176 =  121.6209. This essentially shows we can think about mixed effects models both in the context of modeling the random intercepts or in the context of modeling correlation among residuals!! Super cool!

```
# Get the V matrix of the gls() model
getVarCov(model_gls)
cov2cor(getVarCov(model_gls))

# Print the variances from the mixed model
VarCorr(model)
```

| V Matrix | Estimated Intercepts and Residual Variances from Mixed Model |
|----------|--------------------------------------------------------------|
| <img width="354" height="252" alt="Screenshot 2026-02-21 at 5 10 00 PM" src="https://github.com/user-attachments/assets/a2b0051a-c770-4fb8-8fa3-b857a2222a9c" /> | <img width="255" height="97" alt="Screenshot 2026-02-21 at 5 07 52 PM" src="https://github.com/user-attachments/assets/9ad7ab24-0f14-4281-b176-6fc70a7309b0" /> |