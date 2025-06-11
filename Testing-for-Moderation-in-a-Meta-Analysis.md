# Overview
This wikipage is going to be pretty straightforward, we are going to be demonstrating how to run moderation analyses for metas that have heterogenous data. 

## Generating the data
Below we will be generating a dataset that contains means, sample sizes, and standard deviations of a repeated measures study, where subjects participant in a cognitive task before (pre) and after (post) some type of stressor. Additionally, testosterone was measured before and after as well, and that was generated into an effect size (`test_ES`). We also have characteristics about the studies, such as their quality (Bad, Okay, Good), and about the stressor (Acute, Chronics). This information is important since we can use these variables to test as **moderators**.

We essentially generated the dataset below in a way where we kinda will know how the model will turn out. For example, we are using the following formula to calculate the mean performance after experiencing stress (`mean_post`)

```math
mean_{post_i} =  mean_{pre_i} - \ 0.4 \times SD_{pooled}  - 7 \times stress + 8 \times test_{ES} + e_i
```
where:
- $`mean_{post_i}`$: Mean performance in cognition after a stressor for study *i* 
- $`mean_{pre_i}`$: Mean performance in cognition before a stressor for study *i*
- $`-0.4`$: The effect size of stress on cognitive performance (fixed)
- $`SD_{pooled}`$: The pooled standard deviation between before and after exercise conditions
- $`stress`$: Categorical variable where Chronic = 1, thus representing the effect of Chronic compared to Acute
- $`test_{ES}`$: The effect of testosterone effect size on cognitive performance (continuous)
- $`e_i`$: Error for each study (SD = 3)


```
# Load required packages
library(tidyverse)
library(ggplot2)
library(meta)

# Set seed for reproducibility
set.seed(135) 

# Number of studies
n_studies <- 24

# Generate study characteristics
dat <- data.frame(
  study_quality = rep(c("Good", "Okay", "Bad")), 
  stress_type = rep(c("acute", "chronic")),
  test_ES = round(runif(n_studies, 0.1, 1.5),2),
  n_pre = sample(25:55, n_studies, replace = TRUE)
)

# Rearrange the rows
dat <- dat[sample(1:nrow(dat), replace = FALSE),]

# Add a study id
dat$study_id <- paste0("Study_",1:nrow(dat))
dat <- select(dat, study_id, everything())
row.names(dat) <- 1:nrow(dat)

# Create the sample size after stress exposure
dat$n_post <- dat$n_pre - sample(0:10, n_studies, replace = TRUE)

# Create standard deviations for before and after condtions
dat$sd_pre <- round(runif(n = n_studies, min = 7, max = 12),2)
dat$sd_post <- round(runif(n = n_studies, min = 7, max = 12),2)

# Calculate the mean performance of cognition for pre stress
dat$mean_pre = round(rnorm(n = n_studies, mean = 75, sd = 12),2)

# Make stress_type a factor
dat$stress_type <- as.factor(dat$stress_type)
contrasts(dat$stress_type)

# Calculate the mean of stress condition by including overall effect, and moderation effects (type & test)
# d = (post_mean - pre_mean / SD_pooled)
# post_mean = d * SD_pooled + pre_mean
dat <- dat %>%
  mutate(SD_pooled = round(sqrt(((n_pre - 1)*sd_pre^2 + (n_post - 1)*sd_post^2)/(n_pre + n_post - 2)),2),
         d = - .4,
         mean_post = round((d * SD_pooled + mean_pre) - 7 * as.numeric(stress_type) + 8 * test_ES + rnorm(n = n_studies, mean = 0, sd = 3),2))

# View the data as a table
library(kableExtra)

dat %>%
  kbl(full_width = F) %>%
  kable_minimal()
```

Below we see that we have 20 unique studies (k = 20). From these studies there are some that are bad, okay, and good quality, and we have studies that measured stress as either acute or chronic. We see that we have the variable `test_ES`, which is just an effect size representing how stress influenced testosterone. We have sample sizes, standard deviations, and performance means within the same subjects before a stressor and after a stressor. Visually we can see that some means from `post_mean` look smaller than means from `pre_mean`, indicating that there is likely an effect of stress on cognitive performance. However, we will need to run a random effects meta analysis to confirm.

| Viewing the data as a table |
|-----------------------------|
| <img width="1036" alt="Screenshot 2025-06-11 at 2 20 29 AM" src="https://github.com/user-attachments/assets/39fc24d2-89c4-46b0-a6b8-d31f6d1c79b2" /> |


## Visualize the data
Because we can, and because it is good practice, we can use `ggplot()` from the 'ggplot2' package to start viewing how different variables may have an effect on the effect sizes. For example, we can use boxplots to look at group mean differences in cognitive performance before and after the stressor. We can also look at how this relationship may differ at levels of moderators in our dataset. Below are examples of different plots we can generate from our data.
```
# Convert data to long format to then plot it
dat_long <- dat %>%
  pivot_longer(cols = c(mean_pre, mean_post), names_to = "Condition", values_to = "Mean_Performance") %>%
  mutate(Condition = factor(Condition, levels = c("mean_pre", "mean_post")),
         study_quality = factor(study_quality, levels = c("Bad", "Okay", "Good")))

# Visualize the unadjusted effects (stress, stress_type, testosterone)
dat_long %>%
  ggplot(aes(x = Condition, y = Mean_Performance)) +
  geom_boxplot() +
  theme_classic() +
  labs(title = "Unadjusted effect of Stress on Cognition")

dat_long %>%
  ggplot(aes(x = Condition, y = Mean_Performance, fill = stress_type)) +
  geom_boxplot() +
  theme_classic() +
  labs(title = "Effect of Stress on Cognition Moderated by Stress Type")

dat_long %>%
  ggplot(aes(x = test_ES, y = Mean_Performance, color = Condition)) +
  geom_point() +
  geom_smooth(method = "lm", se = F) +
  theme_classic() +
  labs(title = "Relationship Between Testosteron and Cognition\nBefore and After Stress")

dat_long %>%
  ggplot(aes(x = study_quality, y = Mean_Performance)) +
  geom_boxplot() +
  theme_classic() +
  labs(title = "Effect of Stress on Cognition Moderated by Study Quality")
```

| Mean Difference Before and After a Stressor | Mean Difference Before and After a Stressor at Levels of Stressor Type |
|---------------------------------------------|------------------------------------------------------------------------|
| <img width="508" alt="Screenshot 2025-06-11 at 2 21 14 AM" src="https://github.com/user-attachments/assets/71da4dd0-093d-45fe-8685-5afa2c998eef" /> | <img width="544" alt="Screenshot 2025-06-11 at 2 21 43 AM" src="https://github.com/user-attachments/assets/4f015e73-3c9c-47c2-9d64-519bf2a5cfe1" /> |

| Adjusted Mean Difference Before and After a Stressor at Varying Levels of Testosterone | Overall Mean Performance by Study Quality |
|----------------------------------------------------------------------------------------|-------------------------------------------|
| <img width="489" alt="Screenshot 2025-06-11 at 2 22 04 AM" src="https://github.com/user-attachments/assets/cf7ca5d4-cf63-4c37-a6a3-edd2f5e2dec8" /> | <img width="532" alt="Screenshot 2025-06-11 at 2 22 27 AM" src="https://github.com/user-attachments/assets/e7c7ebf9-eeb9-4efa-9f1c-e041e2579443" />|

## Running a Random Effects Model Meta
Running a meta analysis is really easy with the `metacont()` function, we just insert the means, standard deviations, and sampling sizes and it calculates a random effects meta using Hedges' g for the effect sizes.
 
```
# Run a random-effects meta-analysis
meta_result <- metacont(
  n.e = n_post, mean.e = mean_post, sd.e = sd_post,
  n.c = n_pre, mean.c = mean_pre, sd.c = sd_pre,
  data = dat, sm = "SMD", studlab = study_id, method.smd = "Hedges")

# Summary of results
summary(meta_result)

# Show a forest plot
forest(meta_result)
```

Quick takeaways from our model output below:
- Our pooled effect size is -0.99 ( p < .05), which is a very strong effect size. This means that stress overall negatively affects cognitive performance in a strong manner. 
- Our test for heterogenous data came back significant (p < .001) and our $`I^2`$ is 87.6%, which is ridiculously large, indicating we have a substantial amount of heterogeneity in our data. This means that this dataset is appropriate to run **moderation analysis** on.

| Model Output `forest()`|
|-----------------------|
| <img width="1071" alt="Screenshot 2025-06-11 at 2 27 16 AM" src="https://github.com/user-attachments/assets/8b2a1ed3-6d16-41dd-bec1-01d317a23ecc" /> |

## Moderation Analysis: Subgroup Analysis

