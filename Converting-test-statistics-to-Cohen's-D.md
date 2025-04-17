# Overview
This wiki page will be discussing how to convert test statistics into Cohen's D. We will have several examples from t-statistics and f-statistics. Additionally we will address any limitations.

## t-test (two-independent groups)
### Step 1: Generate dummy data
```
# Set seed
set.seed(123)

# Generate dummy data
n1 <- 50
n2 <- 100
mean1 <- 110
mean2 <- 105
sd1 <- 8
sd2 <- 8

group1 <- rnorm(n=n1, mean = mean1, sd = sd1)
group2 <- rnorm(n=n2, mean = mean2, sd = sd2)

dat <- data.frame(group = c(rep("group1",n1), rep("group2",n2)),
                  score = c(group1, group2))
```

## Step 2: Calculate the t-statistics and Cohen's d
- We will use built in functions to do this but it can be done by hand. 
```
# Calculate t-statisti and Cohen's d
library(effsize)
(t_df <- data.frame(t.statistic = t.test(score~group, data = dat, var.equal = TRUE)$statistic,
           cohen_d = cohen.d(score~group, data = dat)$estimate))
```
| Calculated t-statistic and Cohen's d |
|--------------------------------------|
| ![Screenshot 2025-04-17 at 3 04 20 PM](https://github.com/user-attachments/assets/d93e0514-0551-4c59-b87d-8964eca05763) |

### Step 3: Convert the t-statistic into Cohen's d (when means not reported)
- We will use the following formula to do this:
```math

d = t \times \sqrt{\frac{n_1 + n_2}{n_1 \times n_2}}

```
```
# Calculating Cohen's d from the t-statistic and sample size
t_df$cohen_d_from_t  <- t_df$t.statistic * sqrt((n1 + n2) / (n1 * n2))
t_df
```
| Comparing Cohen'd from t-statistic calc to Cohen'd from means |
|---------------------------------------------------------------|
| ![Screenshot 2025-04-17 at 3 08 25 PM](https://github.com/user-attachments/assets/ba025584-f312-429b-9b7f-fe345c7df9ef) |

### Step 4: Limitations
There are three parameters that go into t-test, these are:
- The sample size (from group 1 and group 2)
- The mean difference (from group 1 and group 2)
- The standard deviations (from group 1 and group 2)

We need to test if calculating Cohen's d from a t-statistic is still accurate if there are differences in group sample sizes, means, or standard deviations. This will inform us of limitations with this approach

... to be continued


## f-test (two independent groups)
- We will use the same data as above.
### Step 1: Generate dummy data
```
# Set seed
set.seed(123)

# Generate dummy data
n1 <- 50
n2 <- 100
mean1 <- 110
mean2 <- 105
sd1 <- 8
sd2 <- 8

group1 <- rnorm(n=n1, mean = mean1, sd = sd1)
group2 <- rnorm(n=n2, mean = mean2, sd = sd2)

dat <- data.frame(group = c(rep("group1",n1), rep("group2",n2)),
                  score = c(group1, group2))
```

## Step 2: Calculate the f-statistics and Cohen's d
- We will use built in functions to do this but it can be done by hand.
```
# Calculate f-statistic and Cohen's d
library(effsize)
(f_df <- data.frame(f.statistic = summary(aov(score~group, data = dat))[[1]]$"F value"[1],
                    cohen_d = cohen.d(score~group, data = dat)$estimate))
```
| Calculated f-statistic and Cohen's d |
|--------------------------------------|
| ![Screenshot 2025-04-17 at 4 04 01 PM](https://github.com/user-attachments/assets/a0ea438e-23d2-4139-a0bf-7e26b7eb1dae) |

### Step 3: Convert the f-statistic into Cohen's d (when means not reported)
- We will use the following formula to do this:
```math

d = \sqrt{\frac{ F \times (n_1 + n_2)}{n_1 \times n_2}}

```

![Screenshot 2025-04-17 at 4 06 03 PM](https://github.com/user-attachments/assets/dbed15c6-e67b-4fd9-9b5f-4fbb15599859)

