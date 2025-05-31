# Overview
Here we will discuss how to run multivariate mixed models in R by using `lmer()` from the 'lme4' package and `MCMglmm()` using the 'MCMglmm' package. We will simulate data that closely parallels data currently being collected for the KBB project.


## Data Generation
The dataset below will be created from 5 variables:
- `houseID`: A household ID identifier- there are 50 of them
- `childID`: This is a unique identifier to all children that data was collected from - there are 118 children
- `KBB_DD_Status`: Tells us whether the child has DD (1) or not (1), about 38% of the children have DD
- `digitLetterSpan`: Performance for a child in the digit letter span task
- `trianglesScore`: Performance for a child in the triangles task

The dataset was created to be in *wide format*. This means there are 118 observations, one for each child. There are 1-4 children nested within a household. A latent construct called `true_iq` was created in the data. This normal distribution of scores was used to generate both `digitLetterSpan` and `trianglesScore`. By doing this, these two outcomes will be expected to be correlated with each other. Error was also added into the creation of the outcomes with `error1` and `error2`, thus changing this parameter will influence how well the model fits the data. 

```
# 1. Load libraries
library(tidyverse)
library(ggplot2)
library(lme4)
library(lmerTest)
library(MCMCglmm)

# Set seed
set.seed(123)

# A) Create household/child structure
n_house <- 50
houseID <- paste0("H", sprintf("%03d", 1:n_house))

# Random number of kids per house (1–4):
kids_per_house <- sample(1:4, n_house, replace = TRUE)

# Build a data.frame with one row per child
dat <- map2_df(houseID, kids_per_house, function(h, k) {
  tibble(
    houseID = h,
    childID = paste0(h, "_C", 1:k)
  )
})

# B) Assign KBB_DD_Status per child (40% “1”)
n_child <- nrow(dat)
dat$KBB_DD_Status <- rbinom(n_child, 1, 0.4)

# C) Simulate a latent “true IQ” per child (random intercept at child level)
true_iq <- rnorm(n_child, mean = 0, sd = 5)

# D) Simulate two outcomes per child, with some shared variance:
error1 <- rnorm(n_child, 0, 3)
error2 <- rnorm(n_child, 0, 3)
dat$digitLetterSpan <- 10 + 2 * dat$KBB_DD_Status + true_iq + error1
dat$trianglesScore  <-  8 + 1.5 * dat$KBB_DD_Status + 0.8 * true_iq + error2
```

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
  labs(title = "Effects of DD Status on Digit Letter Span and Triangles")
  
# Visualize the relationship between the outcomes
dat %>%
  ggplot(aes(x=digitLetterSpan, y=trianglesScore)) +
  geom_point() +
  geom_smooth(method = "lm", se = F, color = "black") +
  labs(title = "Correlation in performance between Digit Letter Span and Triangles")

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
    title = "Households Ordered by Average CompositeScore"
  ) +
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
    x = "Household Mean Composite Score",
    y = "childID (ordered)",
    title = "Households Ordered by Average CompositeScore"
  ) +
  theme_classic()
```

| Effect of DD on Both IQ Tasks | Correlation Between the IQ Measures (Outcomes |
|-------------------------------|-----------------------------------------------|
|![Screenshot 2025-05-31 at 6 40 57 PM](https://github.com/user-attachments/assets/f4c9b599-d0f4-4f67-93b8-bec69b36b316) | ![Screenshot 2025-05-31 at 6 41 13 PM](https://github.com/user-attachments/assets/ede11a4d-42f4-4db0-ab20-c9031a8f594e) |


| Differences in Composite IQ Across Children (Individual Level )| Differences in Composite IQ Across Households (Group Level) |
|----------------------------------------------------------------|-------------------------------------------------------------|
| ![Screenshot 2025-05-31 at 6 44 13 PM](https://github.com/user-attachments/assets/01e1c415-dbf1-40c4-a9d4-7b719c7f48a4) | ![Screenshot 2025-05-31 at 6 44 39 PM](https://github.com/user-attachments/assets/8095f8ca-3809-4c0d-a6a1-dc61a2ba639f) |

## A Priori Variance and Covariance Structures
In order for our multivariate model to run, we have to specify the variance and covariance of our **residual covariance (R)**, **child-level random-effect covariance (G1)**, and our **household-level random-effect covariance**. We can save all of this information into one object we will call `prior_bi`

```
# 1. Re‐define your prior exactly as before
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

