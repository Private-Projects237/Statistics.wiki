# Overview
This wikipage will be comprehensive and detail the difference between fixed effects and random effects models used in meta-analysis. This guide will include generated dummy data by AI, model specification, and model output interpretation.

# Equations for meta-analysis
Below we will be covering equations that are good to know to run meta-analysis. We will be focusing specifically on effect sizes that are used to compare mean differences between two levels of a factor (group differences). Since we are working with samples (not populations), notations for means and standard deviations will use sample notation. 

## 1. Pooled Standard Deviation
The pooled standard deviation is basically a combination of the standard deviations for the treatment group and the control group. For our meta-analysis, this will be a combination of standard deviations between before stress condition and after stress condition. This math here is basically to calculate a value that will be used to standardized mean differences when calculating an effect size. Thus, this value is something we will calculate for each study for it to function as a denominator. 

```math

SD_{pooled} = \sqrt{\frac{(n_{pre} - 1)s_{pre}^2 + (n_{post} - 1)s_{post}^2}{n_{pre} + n_{post} - 2}} 

```
Where:
- $`n_{pre}`$: The sample size before a stressor is introduced
- $`n_{post}`$: The sample size after a stressor is introduced
- $`s_{pre}`$: The standard deviation of cognitive performance before a stressor is introduced
- $`s_{pst}`$: The standard deviation of cognitive performance after a stressor is introduced 

## 2. Cohen's d
This is how we calculate our **effect size**, which represents how much influence a predictor has on our outcome of interest. In our meta, our main effect size of interest will tell us how stress influences cognitive performance. We will expect most of our effect sizes to be negative, which means stress has a **negative** effect on cognition. The math for this is pretty simple, we are subtracting the mean performance of cognitive ability after stress by the mean performance of cognitive ability before stress. However subtracting mean differences is not enough, this needs to be **standardized** to make them comparable across studies. Standardization essentially means we are removing the units of the outcome or changing the units into standard deviations, and we can accomplish this by dividing the mean difference by the pooled standard deviation ($`SD_{pooled}`$).   

```math

d = \frac{\bar{x}_{post} - \bar{x}_{pre}}{SD_{pooled}}

```

Where:
- $`\bar{x}_{post}`$: Mean cognitive performance after being stressed
- $`\bar{x}_{post}`$: Mean cognitive performance before being stressed
- $`SD_{pooled}`$: The pooled standard deviation from equation 1

## 3. Hedges' g
We have calculate effect sizes by using the formula for Cohen's d, but there is a problem. These effect sizes are **biased**, meaning that if used as is in our model, we will produce inaccurate estimates (aka our conclusions would be wrong). This is because calculate Cohen's d for each study does not fully take into account the sample size, thus, studies of different samples sizes in our model will be considered to have the same level of important, which this is not true. Instead, we want effect sizes derived from larger sample sizes to be considered more important, or have more weight- this is because a larger sample size decreases standard errors, making our calculate effect size **more reliable**. Therefore, we can introduce a **correction factor** into our Cohen's d estimate to produce Hedges' g ($`g`$), which is a better version of Cohen's d ($`d`$). (**IMPORTANT**: Mathematically speaking if your full sample size for a study is 20 or larger this wont have much of an effect)

```math 
g = d \times J
```
where:
- $`g`$: Represents Hedges' g
- $`d`$: Represents Cohen's d
- $`J`$: Represents the correction factor (now this is **not** actually the correct equation but its close enough- it was designed by the same person)

```math 
J = 1 - \frac{3}{4(n_{post} + n_{pre}-2) - 1}
```
- $`n_{post} + n_{pre}-2`$ represents the total degrees of freedom

## 4. Standard Error of Hedges' g
Now that we have the bias addressed by calculating Hedges' g in the previous section, we need to now calculate the standard error for this estimate. We simply cannot use the traditional standard error equation ($`SE_{x} = \frac{SD_{x}}{\sqrt{n_{x}}}`$). Instead, we will be using the equation below. This basically tells us a value that if we multiply by ~ 2 and then subtract from and add to Hedges' g, which would produce two values, that we are 95% confident the estimate is within that range. Basically we use standard errors to calculate 95% confidence intervals, which will become important later. Additionally, by eye we can compare standard errors across effect sizes from all the studies, and use that to see if one study has a lot more uncertainty than another. 

```math
SE_{g} = \sqrt{\frac{n_{pre} + n_{post}}{n_{pre}n_{post}} + \frac{g^2}{2(n_{pre} + n_{post})}}
```

## 5. Fixed-Effects Model: Pooled Effect Size (One value)
This is one type of model that we can use to run a meta-analysis, the other being a random effects model. Basically, all of the equations we learned in the previous sections were really to get the data ready, or you can think about it as cleaned, so we can run this model on it. This model calculates a **pooled effect size**, which is jargon for calculating an average effect size or a grand mean effect size. As an example, if we have 10 studies, and from each of them we calculated Hedges' g, to produced 10 Hedges' g, the fixed effects model will take those 10 effect sizes and produce one grand average effect size. However, it does not simply just add them all up and then divide by the total number of effect sizes (aka using the mean formula), but instead it **weights** each effect size first, and then averages them. Here is where the standard errors from Hedge's g come from- those values are used to change how influential that effect size is during the mean calculation, and we can see this with the formula below:

```math
\hat{\theta} = \frac{\Sigma_{i=1}^k w_ig_i}{\Sigma_{i=k}^k w_i}
``` 
where: 
- $`\hat{\theta}`$: The pooled effect size (An average of weighted Hedges' gs)
- $`g_i`$: Hedges' g for study *i*
- $`w_i`$: Weight for study *i*, calculated as the **inverse variance**.

```math
w_i = \frac{1}{SE_{gi}^2}
```
where $`SE_{gi}^2`$ is the standard error of Hedges' g for study *i*

## 6. Standard Error and 95% Confidence Intervals of the Pooled Effect Size (One value)
Above we calculated a pooled effect size, or a grand mean effect size after weighting each effect size by their inverse variance. Anyway, this effect size by itself is meaningless because we do not know if it is **significant** or not. For example, if the pooled effect size is .30, which is technically a moderate effect size, but then we find out it is not significant, then technically that effect size of .30 gets reduced to 0. So we need to test this. We can do this by first calculating that standard error using the formula below. After we have this value, we can use it to calculate a 95% confidence interval for the pooled effect size. If the confidence interval does not contain 0, then that means our effect size is significantly different from 0, meaning there is an effect present in our data. 

```math
SE_{\hat{\theta}} = \sqrt{\frac{1}{\Sigma_{i=1}^k w_i}}
```
where $`w_i`$ is the inverse-variance weight

```math
CI = \hat{\theta} \pm z_{0.975} \times SE_{\theta}
```
where:
- $`\hat{\theta}`$: Pooled effect size from equation 5
- $`SE_{\hat{\theta}}`$: Standard error of the pooled effect size
- $`z_{0.975}`$: Represents the z-score that explains 97.5% of the area under the curve, which is 1.96. This z-score is what we use when we want to calculate 95% Confidence Intervals. 

## 7. Z-Test for Significance (Is there an overall effect?)
Now that we have all of the information that we needed calculated by the fixed-effects model, we can start do some hypothesis testing. Our main research question is seeing if there is an overall effect of stress on cognitive performance. The first thing we need to do is to test whether our pooled effect size, which represents the average of weighted effect sizes for all studies, is significant. More specifically, if it is significantly different than 0. If it is, then by definition this means we reject the null hypothesis and accept that we have enough evidence to be confident that stress affects cognitive performance. We can do the z-test with the simple formula below to calculate a z-statistic.
```math
z = \frac{\hat{\theta}}{SE_{\hat{\theta}}}
```
where:
- $`\hat{\theta}`$: Pooled effect size
- $`SE_{\hat{\theta}}`$: Standard error of the pooled effect size
The outcome of this calculation is a z-score, we can then see that the probability is of getting that z-score by comparing it to a normal distribution. 

## 8. Heterogeneity Test (Cochran’s Q-statistic)
Finding out above whether we have an overall effect or not is **not enough**. Another big component is to identify if we have **heterogeneity** in our data. This means that when we look at our effect sizes across all papers, whether they are all pretty similar to each other or if there are cases where they can get very different from each other. If we have enough cases where effect sizes are deviating a lot from the average, then that means we have **heterogeneity**. This is important because if we do see that, then that means there are other factors we should introduce into our model to see if any of them can explain that difference. Adding these predictors are called **moderators**.

```math
Q = \Sigma_{i=1}^k w_i(g_i - \hat{\theta})^2
```
where:
- $`w_i`$: Weights
- $`g_i`$: Hedges' g for study *i*
- $`\hat{\theta}`$: Pooled effect size

The outcome of this test is a $`Q`$ statistic, which follows a chi-square distribution with *k* -1 degreed of freedom (*k* is the number of studies). Just like the test above, this statistic is paired with a p-value and if that p-value is smaller than 0.05, then that means we have significant heterogeneity in our data.

## I^2 Statistic
Okay so let's say we ran the heterogeneity test above and found out that we do have it. The test came back significant. We do not know from that information alone just **how much** heterogeneity there is in our data. So this is where the $`I^2`$ comes in. This statistic essentially quantifies the proportion of variance that is due to heterogeneity. This value cannot be less than 0, however, there can be a few cases where this is the case to having too much error in the data or a small number of studies. Thus, the `max()` portion is just stating that if this rare case of a negative value being produced, to just replace that value with 0. 

```math
I^2 = max(0, \frac{Q - (k-1)}{Q}) \times 100\%
```

# Part 1: Fixed-Effects Model (By Hand)
Any clown can learn a few functions and run a meta-analysis without really knowing what they are doing. It is much better practice in my opinion to learn how to interpret the formulas above, use them to get the outputs we want and generate results that way. Then, after we think we have a good understanding of the math and the logic for this type of analysis, we can compare our results to the functions that already exist.

## Generating the data
Below we are creating or simulating some dummy data for us to run a meta-analysis on. This data is creating means, sample sizes, and standard deviations for two groups (before stress, after stress) for 10 studies. The outcome that the effect size represents will be change in cognitive performance. Thus, this simulated data should be a bit similar to the data we will expect for our data. Additionally we specified that the pooled effect size for this data should be around *d* = -0.5.

```
# Load required packages
library(tidyverse)
library(meta)  # For meta-analysis
library(dplyr)  # For data manipulation

# Set seed for reproducibility
set.seed(127)

####
######## Part 1: Generating the data
####

# Simulate data for 10 studies (fixed-effects model, low heterogeneity)
n_studies <- 10
effect_true <- -0.5 # Cohen's d
study <- paste0("Study_", 1:n_studies)

# Sample sizes of each groups across studies
n_after_stress <- sample(x = 5:35, size = n_studies, replace = TRUE)  
n_before_stress <- sample(x = 5:35, size = n_studies, replace = TRUE)    

# Standard deviation for each group across studies               
sd_after_stress <- runif(n = n_studies, min = 8, max = 12)
sd_before_stress <- runif(n = n_studies, min = 8, max = 12)             

# Calculate the mean of the before_stress group
mean_before_stress <- runif(n = n_studies, min = 50, max = 60)  

# To calculate the mean of the after_stress group, we first need to calculate SD_pooled
pooled_sd <- sqrt(((n_after_stress - 1) * sd_after_stress^2 + (n_before_stress - 1) * sd_before_stress^2) / (n_after_stress + n_before_stress - 2))

# With SD_pooled calculated, we can rearrange Cohen's d formula to calculate the after_stress group means
mean_after_stress <- mean_before_stress + effect_true * pooled_sd

# Add some error into the means to simulate sampling error
mean_after_stress <- mean_after_stress + rnorm(n = n_studies, 0, 1.5)
mean_before_stress <- mean_before_stress + rnorm(n_studies, 0, 1.5)


# Create dataset
fixed_data <- data.frame(
  study = study,
  mean_after_stress = mean_after_stress,
  mean_before_stress = mean_before_stress,
  sd_after_stress = sd_after_stress,
  sd_before_stress = sd_before_stress,
  n_after_stress = n_after_stress,
  n_before_stress = n_before_stress
)

# Round numeric columns for clarity
fixed_data <- fixed_data %>%
  mutate(across(where(is.numeric), ~round(.x, 2)))

# Save this dataset into another one for later testing
fixed_data2 <- fixed_data

# Visualize the data
library(kableExtra)

fixed_data %>%
  kbl(caption = "Generated data to run a fixed effects model on", full_width = F) %>%
  kable_minimal()
```

Below we can view our data and make some predictions about what we are going to find when we run our analyses. Starting with the means, we see that mean performance for cognitive performance in the `mean_afer_stress`column look to be smaller than those in the `mean_before_stress`, which hints that the introduction of stress leads to poor cognitive performance. We can then look at our standard deviations, we see that comparing `sd_after_stress` and `sd_berfore_stress` that they look very similar. This indicates that no matter what condition, people still tend to score near each other across conditions. The `n_after_stress` and `n_before_stress` do not make too much sense because it should not be possible that the sample size just increases after stress, we will ignore this for now but just make note that sample sizes between time points differ. It shouldn't invalidate our results tho- just something that I am lazy to modify code to make it more realistic. However, we should take note that some studies clearly have smaller sample sizes than others- this will be important for later.

| Visualizing the Generated Data |
|--------------------------------|
| <img width="907" alt="Screenshot 2025-06-10 at 12 22 19 PM" src="https://github.com/user-attachments/assets/c96665fe-084f-42b7-a63d-778e72398366" /> | 

## Calculating Statistics to Prepare Data for the Model
As mentioned before, we need to make some transformations to the data so it can be appropriate to run a fixed effects model on it. We need to essentially do the following in this order for **each study**:
1. Calculate the pool standard deviations
2. Calculate effect sizes using Cohen's d 
3. Introduce a correction factor to Cohen's d to convert it into Hedges' g
4. Calculate the standard errors for Hedges' g

```
# Calculate the pooled standard deviation
fixed_data2 <- fixed_data %>% 
  mutate(SD_pooled = round(sqrt(((n_after_stress - 1)*sd_after_stress^2 + (n_before_stress)*sd_before_stress^2)/(n_after_stress + n_before_stress -2)),2))

# Calculate Cohen's d
fixed_data2 <- fixed_data2 %>%
  mutate(Cohens_d = round((mean_after_stress - mean_before_stress)/SD_pooled,2))

# Calculate the correction factor (J)
fixed_data2 <- fixed_data2 %>%
  mutate(J = round(1 - (3/(4*(n_after_stress + n_before_stress - 2) - 1)),2))

# Calculate Hedges' g
fixed_data2 <- fixed_data2 %>%
  mutate(Hedges_g = round(J* Cohens_d,2))

# Calculate the standard errors for Hedges g
fixed_data2 <- fixed_data2 %>%
  mutate(Hedges_g_SE = round(sqrt( ((n_after_stress + n_before_stress)/(n_after_stress * n_before_stress)) + (Hedges_g^2/(2*(n_after_stress + n_before_stress)))),2))

# Keep variables of interest
fixed_data2 <- select(fixed_data2, study, SD_pooled:Hedges_g_SE)

# View the table
fixed_data2 %>%
  kbl(caption = "Calculate Effect Sizes and Standard Errors to Run Fixed Effects Model", full_width = F) %>%
  kable_minimal()
```

Below is the information that we calculated using custom functions in R- basically we can consider these calculations as doing it by hand. A few things to note:
- `SD_pooled`: This represents the pooled standard deviations, notice that across studies they are all similar- this is because the standard deviations of both groups initially were similar- making these values consistent with out expectation.
- `Cohens_d`: This is our effect size, representing the effect of stress on cognition. As hypothesized, we would expect stress to have a negative effect on cognitive performance, and here we can see that across the 10 studies that seems to be the case. However, there is variation (d = -.06 to - .77). 
- `J`: This is the correction factor, or a weight that we will give to the effect size (Cohen's d) to convert it into Hedges' g. If we go back to the table above, we can see that studies with smaller sample sizes, like `Study_2` was given a smaller weight!
- `Hedges_g`: This is the effect size we will be using for the fixed-effects model. Notice it is very similar to the effect sizes from Cohen's d. This is to be expected since none of the studies in this simulated data really had a 'small' sample size (total sample size is less than 20). 
-  `Hedges_g_SE`: These are the standard errors for each Hedges g. As is they are not very meaningful, but they are needed to run the fixed-effects model. 

| View Effect Sizes and Standard Errors |
|---------------------------------------|
| <img width="590" alt="Screenshot 2025-06-10 at 12 31 36 PM" src="https://github.com/user-attachments/assets/533ca417-3346-49af-bd71-220daf430a22" /> |

## Running a Fixed-Effects Model (by-hand)
Now that we have the data ready for analysis, we will do four tests. The first two tests are pretty redundant but they are fun to know:
1. Testing significance of the pooled effect size by using 95% CI
2. Testing significance of the pooled effect using z-test
3. Testing homogeneity using Cochran's Q test
4. Calculating $`I^2`$

```
# Calculate the pooled effect size (one value)
fixed_data2 <- fixed_data2 %>%
  mutate(w = round(1/Hedges_g_SE^2,2),
         theta = round(sum(w*Hedges_g)/sum(w),2))

# Calculate 95% CI for the pooled effect size
fixed_data2 <- fixed_data2 %>%
  mutate(theta_SE = round(sqrt(1/sum(w)),2),
         lower_bound = round(theta - 1.96 * theta_SE,2),
         upper_bound = round(theta + 1.96 * theta_SE,2))

# Print the fixed_data2
fixed_data2

# Calculate a Z-test
z_stat = unique(fixed_data2$theta)/unique(fixed_data2$theta_SE)
z_stat

# Get the p-value associated with that statistic
round(pnorm(z_stat),8)

# Test heterogeneity
fixed_data2 <- fixed_data2 %>%
  mutate(Q = round(sum(w * (Hedges_g - theta)^2),2))

Q = unique(fixed_data2$Q)
k = length(unique(fixed_data$study)) -1

# Get the p-value of the Q-statistic
round(1 - pchisq(Q, k),8)

# Calculating the I^2
max(0, round(((Q - (k - 1)) / Q) * 100,2))
```

The model output below is kinda ugly but it does tell us everything we need to know:
- **inverse variance**: We see the weight added from the inverse variance for each effect size (`w`)
- **Pooled Effect Size**: We see that the pooled effect size is -0.51 (`theta`)
- **Pooled Effect Size Standard Error**: We see the standard error specifically for the pooled effect size is 0.1 (`theta_SE`)
- **Testing Significance Using 95%**: With the standard error for the pooled effect size, we can construct 95% CI where if the value 0 is **not** within the lower (-0.71) and upper bound (-0.31), then that means -0.51 is significant (which it is).
- **Testing Significance using Z-test**: This is redundant to the 95% CI test, but if we take our pooled effect size (-0.51) and divide it by its standard error (0.1), then that will produce a **z-score** (z = -5.1). When comparing where this z-score is on a normal distribution, we get a significant p-value (p = 1.7e-07) 
- **Testing Homogeneity:** The null hypothesis for this test is that the effect sizes are homogenous. Therefore having a significant p-value rejects this null hypothesis, which supports heterogeneity. We used math to calculate Q, which we can think of like a Q-score (similar to the idea of a z-score). We can then compare this Q-score to a **chi-square** distribution with the correct degrees of freedom (k= 9) to obtain a p-value. The p-value (p = 0.7753375) was **not significant**, which means **our data is homogenous**.
- **Percentage of Variance Explained through Heterogeneity:** This test makes sense if the homogeneity test was significant, regardless we will do the math anyway. We ended up getting a negative $`I^2`$, which is not possible, so instead we will report it as 0. 

| Fixed Effects Model Results |
|-----------------------------|
| <img width="783" alt="Screenshot 2025-06-10 at 1 09 51 PM" src="https://github.com/user-attachments/assets/ddbdff61-5b9b-4e37-97ec-73fea7a44106" /> |

## Running a Fixed-Effects Model Through Respected Functions (Recommended)
Now that we have obtained our results from above, we can use two custom functions from the 'meta' package that does all of this math for us behind the scenes. The first function is `metacont()`, which runs the fixed effects model from just means, standard deviations, and sample sizes. We can specify if we want Hedges' g or not, which is what we will input as an argument. The outcome is literally every test we covered above. We can then take that summary information and run it through the `forest()` function so it can display it as an image. 

```
# Calculate everything we need to know
meta <- metacont(n.e = n_after_stress, mean.e = mean_after_stress, sd.e = sd_after_stress, 
                 n.c = n_before_stress, mean.c = mean_before_stress, sd.c = sd_before_stress, 
                 data = fixed_data3, sm = "SMD", studlab = study, method.smd = "Hedges")


# Print out the summary
summary(meta)

# Plot it out
forest(meta)
``` 

Below we get confirmation that we were able to calculate nearly the same estimates as this output in the previous two sections. This is great since it shows that we know what we are doing and it should make interpreting this output much easier.  

| Summary output of `metacont()` |
|--------------------------------|
| <img width="591" alt="Screenshot 2025-06-10 at 1 05 31 PM" src="https://github.com/user-attachments/assets/3fcda343-0e8e-4166-a5cf-ef8ca1566a40" /> |

The information below is the same as the information from the summary table- it just includes a visualization for the effect sizes (Hedges' g)

| `forest()` of the summary output |
|----------------------------------|
| <img width="1073" alt="Screenshot 2025-06-10 at 1 14 12 PM" src="https://github.com/user-attachments/assets/c9f3fd54-d4ad-4ba8-87f4-5ab5eb846732" /> |

# Part 2: Fixed Effects Model with Moderation Analysis
