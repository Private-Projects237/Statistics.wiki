# Overview
Here we will discuss how to run multivariate mixed models in R by using `lmer()` from the 'lme4' package and `MCMglmm()` using the 'MCMglmm' package. We will simulate data that closely parallels data currently being collected for the KBB project. The goal is to explain how to use either approach, what are their pros and cons, compare how they can be beneficial compared to typical univariate models, and discuss how to calculate power from these models + identify sample sizes needed to find 80% power for an underpowered fixed effect of interest (`KBB_DD_Status`).  


## Data Generation
The dataset below will be created from 5 variables:
- `houseID`: A household ID identifier- there are 50 of them
- `childID`: This is a unique identifier to all children that data was collected from - there are 118 children
- `KBB_DD_Status`: Tells us whether the child has DD (1) or not (1), about 37% of the children have DD
- `digitLetterSpan`: Performance for a child in the digit letter span task
- `trianglesScore`: Performance for a child in the triangles task

The dataset was created to be in *wide format*. This means there are 118 observations, one for each child. There are 1-4 children nested within a household. A latent construct called `true_iq` was created in the data. This normal distribution of scores was used to generate both `digitLetterSpan` and `trianglesScore`. By doing this, these two outcomes will be expected to be correlated with each other. An effect of household was also given named `u_house`- this will ensure we will some some variability for the cluster level intercepts. Error was introduced into the creation of the outcomes with `error1` and `error2`, thus changing this parameter will influence how well the model fits the data. 

From the code below, we want to generate outcomes where some of the variance is explained by `KBB_DD_Status`, a dichotomous variable where 0 indicates a child has no DD and 1 indicates that they do. The average effect of DD on digit letter span should be -3 and -2.5 on triangles. Additionally we set both outcomes to correlate with each other roughly to 0.7. 

```
# Load in packages
library(tidyverse)
library(ggplot2)
library(psych)
library(lme4)
library(lmerTest)
library(effectsize)
library(MCMCglmm)

# Set seed
set.seed(123)

# 1) Create household/child structure as before:
n_house <- 50
houseID <- paste0("H", sprintf("%03d", 1:n_house))
kids_per_house <- sample(1:4, n_house, replace = TRUE)

dat <- map2_df(houseID, kids_per_house, function(h, k) {
  tibble(houseID = h, childID = paste0(h, "_C", 1:k)
  )
})

# 2) Assign child-level status:
n_child <- nrow(dat)
dat$KBB_DD_Status <- rbinom(n_child, 1, 0.4)

# 3) Simulate a true child IQ:
true_iq <- rnorm(n_child, mean = 0, sd = 5)

# 4) Simulate one random intercept per houseID (SD = 2.0):
house_effects <- tibble(houseID = houseID, u_house  = rnorm(n_house, mean = 0, sd = 2.0))

# 5) Join the house effect back to each child:
dat <- dat %>%
  left_join(house_effects, by = "houseID")

# 6) Create a numeric version of houseID (helps label for power curve)
dat$houseID_num <- as.integer(factor(dat$houseID))

# 7) Simulate residual errors at the child-outcome level:
error1 <- rnorm(n_child, 0, 3)
error2 <- rnorm(n_child, 0, 3)

# 8) Now include u_house in each outcome
dat$digitLetterSpan <- 10  - 3 * dat$KBB_DD_Status + true_iq + dat$u_house + error1
dat$trianglesScore <- 8 - 2.5 * dat$KBB_DD_Status + 0.7 * true_iq + dat$u_house + error2
```

## Brief Data Description
We can use functions from the 'psych' package to get quick descriptives of our data between groups (DD vs noDD).

```
# Check the effect of KKB_DD_status
describeBy(dat$digitLetterSpan, dat$KBB_DD_Status)
describeBy(dat$trianglesScore, dat$KBB_DD_Status)
```

| Mean Difference Between Groups for Both Outcomes |
|--------------------------------------------------|
| ![Screenshot 2025-06-01 at 9 52 03 PM](https://github.com/user-attachments/assets/e37e180c-992e-459d-a0c2-40d44f269e8b) |


## Visualize the data

```
# Visualize the unadjusted fixed effect influence the outcomes
dat %>%
  pivot_longer(cols = c(digitLetterSpan, trianglesScore),
               names_to = "Task",
               values_to = "Score") %>%
  mutate(KBB_DD_Status = factor(KBB_DD_Status)) %>%
  ggplot(aes(x = KBB_DD_Status, y = Score, fill = Task)) +
  geom_boxplot() +
  labs(title = "Effects of DD Status on Digit Letter Span and Triangles") +
  theme_classic()

# Visualize the relationship between the outcomes
dat %>%
  ggplot(aes(x=digitLetterSpan, y=trianglesScore)) +
  geom_point() +
  geom_smooth(method = "lm", se = F, color = "black") +
  labs(title = "Correlation in performance between Digit Letter Span and Triangles") +
  theme_classic()

# Visualize the variability in child performance
dat %>%
  mutate(compositeScore = digitLetterSpan + trianglesScore) %>%
  group_by(childID) %>%
  summarize(mean_composite = mean(compositeScore)) %>%
  mutate(childID = fct_reorder(childID, mean_composite)) %>%
  ggplot(aes(x = mean_composite, y = childID)) +
  geom_point(size = 1) +
  labs(
    x = "Child Mean Composite Score",
    y = "childID (ordered)",
    title = "Children Ordered by Average Composite Score"
  ) +
  theme_classic()

# Visualize the influence of Household on both outcomes averaged
dat %>%
  mutate(compositeScore = digitLetterSpan + trianglesScore) %>%
  group_by(houseID) %>%
  summarize(mean_composite = mean(compositeScore)) %>%
  mutate(houseID = fct_reorder(houseID, mean_composite)) %>%
  ggplot(aes(x = mean_composite, y = houseID)) +
  geom_point(size = 2) +
  labs(
    x = "Household Mean Composite Score",
    y = "houseID (ordered)",
    title = "Households Ordered by Average Composite Score"
  ) +
  theme_classic()

```

| Effect of DD on Both IQ Tasks | Correlation Between the IQ Measures (Outcomes |
|-------------------------------|-----------------------------------------------|
|![Screenshot 2025-06-01 at 9 53 51 PM](https://github.com/user-attachments/assets/c08ba21a-fd1a-4f6b-a67d-7760d8bc5f20) | ![Screenshot 2025-06-01 at 9 54 27 PM](https://github.com/user-attachments/assets/c2b05e5a-e2de-4857-94ab-a319ec1f59c9) |

| Differences in Composite IQ Across Children (Individual Level )| Differences in Composite IQ Across Households (Group Level) |
|----------------------------------------------------------------|-------------------------------------------------------------|
| ![Screenshot 2025-06-01 at 9 57 19 PM](https://github.com/user-attachments/assets/85ff54ed-29d7-4c8d-bf5d-8dac7a2f506d)| ![Screenshot 2025-06-01 at 9 55 05 PM](https://github.com/user-attachments/assets/feb1a7bd-718a-4944-9c6b-4d8407275a61) |


# Part 1: Univariate Model Approach
We can start by discussing the univariate model approach. This simply means that we have a single outcome in our model. Therefore, we will be running the same mixed model on two outcomes separately. We will specify the `KBB_DD_Status` fixed effect and introduce `houseID` as the cluster level random effect to account for dependencies within our data. 

```
## Part 1: Running the models separately 
uni_mod1 <- lmer(digitLetterSpan ~ KBB_DD_Status + (1|houseID), data = dat)
uni_mod2 <- lmer(trianglesScore ~ KBB_DD_Status + (1|houseID), data = dat)

# Obtain their summaries
summary(uni_mod1)
summary(uni_mod2)
```

Below we have the output of the two models. For the random effects, we see that there is some variability from the household random intercepts, which is a good thing. However, we are mostly interested in the KBB_DD_Status fixed effect. As we can see, the estimate is negative as we expected but they are kinda off from what we programmed initially during the outcome creation. More importantly, we see that it is not significant in both models, indicating that the effect is underpowered. 

| Digit Letter Span Model | Triangles Model |
|-------------------------|-----------------|
| ![Screenshot 2025-06-01 at 10 02 37 PM](https://github.com/user-attachments/assets/3fedf5d1-9432-4868-9940-747a76e7c9f7) | ![Screenshot 2025-06-01 at 10 02 55 PM](https://github.com/user-attachments/assets/564a3793-2552-4a90-aad9-6f97ee712211) |

## Univariate Effect Size
We can follow this up by calculating an effect size for KBB_DD_Status. There is some controversy in doing this, however we are going to use the `t_to_eta2()` function from the 'effectsize' package to calculate it. This function takes test statistics and converts them into partial eta squared. 

```
# Check what the 'effect size' of the data is
t_to_eta2(-1.767, 111.8100)
t_to_eta2(-1.41, 109.0328)
``` 

From the output below, we can see that the effect size looks pretty weak. 

| Univariate Model Fixed Effect Partial Eta Square |
|--------------------------------------------------|
| ![Screenshot 2025-06-01 at 10 11 12 PM](https://github.com/user-attachments/assets/4aee4ed3-48f4-46e2-a878-8a200a0f3568) |

## Power Analysis
A more informative approach is to run a power analysis on the fixed effect instead. This tells you if your predictor is underpowered or not. We can use the `powerSim()` function from the 'simr' package to calculate the power. We then specify which fixed effect from the model we are interested in knowing the power of and then we specify what test to run. We will use a t-test since that was the test statistic used in the univariate model. By default, the function will run 1,000 simulations. 

```
# Power analysis
powerSim(uni_mod1, test = fixed("KBB_DD_Status", "t"))
powerSim(uni_mod2, test = fixed("KBB_DD_Status", "t"))
```

Not surprisingly, the power analyses confirmed that the fixed effect was underpowered for predicting both digit letter span (41.30%) and triangles (28.60%).

| KBB_DD_Status Power for Digit Letter Span | KBB_DD_Status Power for Triangles |
|-------------------------------------------|-----------------------------------|
| ![Screenshot 2025-06-01 at 10 16 33 PM](https://github.com/user-attachments/assets/abe00db8-aaec-4bad-b1e2-f6b44c32d3a6) |  ![Screenshot 2025-06-01 at 10 16 54 PM](https://github.com/user-attachments/assets/958a9fe3-8540-4422-b4c5-f1c119bc66a9) |

# Part 2: Bayesian Multivariate Mixed Models
This next section is going to cover running multivariate mixed models using the bayesian approach. We are starting with this model because it is able to produce the most accurate outputs. We can do this in R by using the `MCMCglmm()` function from the 'MCMCglmm' package. Overall this approach is the best approach in obtaining the correct estimates of the fixed effects, detailed information about the modeled variance and covariance structure of the random effects, both for the G-structure (random intercepts variance) and the R-structure (residual error variance). To start we need to create the following object named 'prior_bi'. This is a list that contains matrices which specify the variance and covariance of the G and R structures. This needs to be created or the model will not run. 

```
# 1. Create the prior_bi object
prior_bi <- list(
  R = list(V  = diag(2), nu = 2),
  G = list(
    G1 = list(V = diag(2), nu = 2),
    G2 = list(V = diag(2), nu = 2)
  )
)
```
| Inside of `priori_b`|
|---------------------|
| ![Screenshot 2025-05-31 at 6 57 28 PM](https://github.com/user-attachments/assets/188011c0-2d5a-4c60-8e61-fca4c39284b0) |


## Running the Multivariate Model
The model below will produce an output with a lot of information. It will produce the output for the **G-structure** (there are as many as the number of random intercept specifications in the model), **R-structure**, and the **fixed effects**. We first need to fundamentally understand what the point of models are, and that their utility (specifically in mixed-models) is to outline how the variance of the outcome is being partitioned (random effects + level-1 residuals), confirm whether predictors in the model are meaningfully explaining the variance of the outcomes (fixed effects), and return how much variance is not being explained. 
   
Let's begin with some descriptive first:
```
var(dat$digitLetterSpan) 
var(dat$trianglesScore)
```
Below is the variance of both of our outcomes- this will become important in the model output portion. 

| Variance of the Outcome |
|-------------------------|
| ![Screenshot 2025-06-01 at 6 30 34 PM](https://github.com/user-attachments/assets/8930bb0f-15c2-4154-870c-9677299b8eaf) |


Below we specify the model and there is a lot to cover to make sense of what we are doing. 
- `fixed  = cbind(digitLetterSpan, trianglesScore) ~ trait + trait:KBB_DD_Status - 1`: This line is where we specify our outcome and our fixed effect. By placing both of our outcome variables in `cbind()`, we are basically telling the function we will be modeling both outcomes simultaneously. 

```
# 2. Convert to base data.frame
dat <- as.data.frame(dat)

# 3. Fit MCMCglmm with the entire fixed formula on one line
m_mcmc <- MCMCglmm(
  fixed  = cbind(digitLetterSpan, trianglesScore) ~ trait + trait:KBB_DD_Status - 1,
  random = ~ us(trait):childID + us(trait):houseID,
  rcov   = ~ us(trait):units,
  family = c("gaussian", "gaussian"),
  data   = dat,
  prior  = prior_bi,
  nitt   = 13000,
  burnin = 3000,
  thin   = 10
)

summary(m_mcmc)
```

| Summary Output |
|----------------|
| <img width="677" alt="Screenshot 2025-06-01 at 4 57 11 PM" src="https://github.com/user-attachments/assets/92b5c9d9-2279-47fc-b284-b5b8491ac9a3" /> |

The summary output is extensive, but we are going to break down and interpret each part. 

**Child Level Random Effects ((G- Structure 1)**
- 12.765 = represents the variance of the child level intercepts for digit letter span
- 8.821 = represents the variance of the child level intercepts for triangles
- 6.767 = represents the covariance of the child level intercepts between digit letter span and triangles

**Household Level Random Effects (G- Structure 2)**
- 1.230 = represents the variance of the household intercepts for digit letter span
- 1.025 = represents the variance of the household intercepts for triangles
- 0.477 = represents the covariance between digit letter span and triangles household intercepts

**Residual Variance (R- Structure)**
- 25.07 = represents the variance of the outcome digit letter span that was unable to be explained by the fixed effects and random effects in the model
- 17.25 = represents the variance of the outcome triangles that was failed to be explained by the fixed effects and the random effects in the model
- 17.39 = represents that there is a correlation between the errors
- Note: The higher residual variance for digit letter span (25.07) than triangles (17.25) could indicate that there was more noise in that data or that it requires additional predictors that are missing in the model.
 
**Fixed effects**
- 9.7222 = represents the y-intercept (the mean) of digit letter span for when the predictor KBB_DD_status = 0, therefore this is the expected mean performance of children in the sample without DD. 
- 7.5514 = represents the y-intercept (the mean) of triangles for when the predictor KBB_DD_status = 0, therefore this is the expected mean performance of children in the sample without DD>
- 3.1990 = represents the effect of DD status (aka KBB_DD_status = 1) on digit letter span. This estimate is also significant, indicating that there is an effect of DD on this outcome (ironically in the opposite way we would have predicted).
- 2.5210 = represents the effect of DD status (aka KBB_DD_status = 1) on triangles. This estimate is also significant, indicating that there is an effect of DD on this outcome (ironically also in the opposite way we would have predicted).

**Partitioning the variance of the outcome**
- Letter Digit Span: The original variance of this outcome as shown above is 40.03365
    - This variance was split into the influence of child (12.765), household (1.230), and residual (25.07). Thus if we add these together we get 12.765 + 1.230 + 25.07 = 39.065. This tells us that variance wise the fixed effect alone is explaining almost nothing. 
- Triangles: The original variance of this outcome as shown above is 27.096
    - This variance was split into the influence of child (8.821), household (1.025), and residual (17.25). Thus if we add these together we get 8.821 + 1.025 + 17.25 = 27.096. This tells us that variance wise the fixed effect alone is explaining literally nothing lol.



