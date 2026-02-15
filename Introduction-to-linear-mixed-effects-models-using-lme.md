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
n_obs  <- 5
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

Below we have the model summary, the math showing how the outcome variance was partitioned and how the elements were used to calculate the variance estimates. Starting with the model summary, we see that overall we were able to recover the true values but with slightly less precision than we had with the much larger sample. For the outcome variance partitioned, we see that the math came out to be very close, which is good. Where it gets interesting however is what happens when we try to calculate the variance estimates from the model elements, we fully **underestimate** them and this is not a bug!

| Model Summary | Outcome Variance Partitioned | Variances Calculated from Model Elements |
|---------------|------------------------------|------------------------------------------|
| <img width="481" height="383" alt="Screenshot 2026-02-14 at 10 29 52 PM" src="https://github.com/user-attachments/assets/4ab7f355-5542-43eb-a868-126ee2b054e6" /> | <img width="284" height="187" alt="Screenshot 2026-02-14 at 10 30 37 PM" src="https://github.com/user-attachments/assets/bd6bcabc-b4ab-4606-ae8a-003a54d62056" /> | <img width="253" height="189" alt="Screenshot 2026-02-14 at 10 35 50 PM" src="https://github.com/user-attachments/assets/11965ba1-ca07-4530-a5d0-57fd3bd672e1" /> |

#### Best Linear Unbiased Predictors (BLUBs)

So this is the portion where things start to get interesting. In the previous section I was making it sound like the estimated variances are calculated by the model elements for the random and residual effects. But this is not true, it is actually the other way around! In that the model estimates the variances and from that produces **predicted random intercepts**, which can be accessed with the ranef() function. So how does it do it? By using this following formula:

```math
\gamma = \frac{\sigma_u^2}{\sigma_u^2 + \sigma^2/n}
``` 
such that:

```math
\mathrm{Var}(\hat{u}_i) = \gamma \times \sigma_u^2
```

So since each person had 5 observations, and we know this because in the model summary we see 150 observations from 30 groups (assuming each person had the same number of observations), we can get a feel for how that will influence the calculation of our predicted random intercepts. Basically, we see in the formula that we are taking the variance of the intercepts and diving it by the total variance (intercepts plus error). However, there residual part of the variance is divided by 'n', which is the number of observations for that subject. Thus, we can introduce our data into the formula as follows:

```math
\gamma = \frac{\sigma_u^2}{\sigma_u^2 + \sigma^2/n} = \frac{29.57639}{29.57639 + 88.41627/5} = 0.626
``` 
such that

```math
\mathrm{Var}(\hat{u}_i) = \gamma \times \sigma_u^2 = 0.626 \times 29.576 = 18.515
```

Notice how with this formula we were able to calculate the **shrinked variance** of the random intercepts. Additionally the residuals are also calculated from these predicted random intercepts which is why that variance is also shrunk. 

Anyway, the reasoning for covering this section was just to demonstrate how linear mixed-effects models are in general kinda odd due to this correction factor that they have embedded within them. 

However, we still need to investigate if this **shrinkage** in anyway interferes with how our fitted values are calculated which need to be accurate to then obtain the residuals. 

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
| <img width="817" height="212" alt="Screenshot 2026-02-14 at 11 22 57 PM" src="https://github.com/user-attachments/assets/9cc6a0e6-01bc-4330-8d93-1413adb9b564" /> |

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

Below is the code to specify the empty model with compound symmetric correlated errors. Notice the code for the error correlation is quite long. We need to specify the 'correlation' argument and then tell it we want compound symmetric errors with the `corCompSymm()` function. Within that function, the most important part is to specify how we want the errors correlated, and that is done by introducing 'subject' telling the model to correlate the residuals only within subjects. 

```
# Fitting an empty mixed effects model using a general least square (gls) function with Compound Symmetry Residuals
model_cs <- gls(y~1, 
                data = data, 
                correlation = corCompSymm(value = 0, form = ~1 | subject, fixed = FALSE))

# Get the model summary
summary(model_cs)
```

The model summary is actually very simple. There are really only two things that we care about. The first is the intercept of the fixed effect which is 9.922493 and the second is the average correlation of residuals within subjects which is 0.2506618.

| Model Summary |
|---------------|
| <img width="482" height="417" alt="Screenshot 2026-02-15 at 12 26 45 AM" src="https://github.com/user-attachments/assets/57446b4f-ee3c-47b4-a3c1-51b09b6e3537" /> |

Now this is where things get interesting, technically this is not the correct order but we will pretend it is for simplicity. The model has already estimated the variance of the outcome using maximum likelihood, the same way our mixed effect model did above, and this value will be extremely close to the variance of the outcome from the sample data. If we take this variance and multiply it by the correlation of the residuals = 117.1987 * 0.2506618 = 29.377, which is basically tau or the variance of the random intercepts!! And if we want to know what the variance of the residuals are after controlling for tau we can just 117.1987 - 29.377 = 87.821. This essentially shows we can think about mixed effects models both in the context of modeling the random intercepts or in the concept of modeling correlation among residuals!! Super cool!

```
# Get the total residual variance and the average covariance among errors nested within a cluster
(marg_cov <- getVarCov(model_cs, type = "marginal")[1:4, 1:4])
cov2cor(marg_cov)

# Compare the top to the variance estimates of our mixed effects model
VarCorr(model)
```

| Total Error Variance + Covariance of Nested Residuals | Estimated Intercepts and Residual Variances from Mixed Model |
|-------------------------------------------------------|--------------------------------------------------------------|
| <img width="359" height="218" alt="Screenshot 2026-02-15 at 12 34 46 AM" src="https://github.com/user-attachments/assets/4f59501c-170b-4449-a39c-16073b5a311d" /> | <img width="330" height="137" alt="Screenshot 2026-02-15 at 12 35 39 AM" src="https://github.com/user-attachments/assets/cffc7ed6-4a82-4304-ba16-21992e3fb2b9" /> |

