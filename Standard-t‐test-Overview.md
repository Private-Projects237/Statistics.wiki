# Overview
Here we will be discussing some general knowledge revolving a simple statistical analysis, the t-test. Specifically, the **independent two-sample t-test**, which is the most common. This test is used to compare mean differences in a continuous outcome between two groups (or two levels of a factor).

## Assumptions:
Here are general assumptions of a standard t-test. There are technically more assumptions but they only count to specific t-tests:
1. The outcome variable is continuous
2. The data were sampled at random 
3. The distribution of the residuals are normally distributed
4. The variance of the continuous variable between groups is similar
5. Observations are independent both within and between groups


## Step 1: Generating Some Data in R:

```
# Load in packages
library(tidyverse)
library(ggplot2)
library(effsize)

# Create list for plots
plot_list <- list()
description_list <- list()

# Create dummy data
# Set parameters
n = 50
group1_mean = 100 
group2_mean = group1_mean

# Create dummy data
x <- rep(c("group1","group2"), each = 50)
y <- c(rnorm(n=n, mean = group1_mean, sd = 15), 
       rnorm(n=n, mean = group2_mean, sd = 15))

for(ii in 1:10) {
  
  # Create a dataset
  dat <- data.frame(x, y)
  
  # Increase the mean of group2
  dat <- dat %>%
    mutate(y = ifelse(x == "group2", y + ii, y))
  
  # Calculate descriptives
  dat <- dat %>%
    group_by(x) %>%
    mutate(group_mean = mean(y),
           sd_y = sd(y),
           se = sd_y/sqrt(n),
           lower.CI = group_mean - 1.96*se,
           upper.CI = group_mean + 1.96*se)
  
  # Check variances first
  var_test <- var.test(y~x, data = dat)
  
  if(var_test$p.value > .05) {
  # Run a t-test
  mod <- t.test(y~x, data = dat, var.equal = TRUE)
  t_test <- "Standard"
  } else {
    # Run a welch's t-test
    mod <- t.test(y~x, data = dat, var.equal = FALSE)
    t_test <- "Welch's"
  }
  
  # Calculate effect size
  cohen_d <- cohen.d(y ~ x, data = dat)
  
  # Create a dataset that contains all info we will need
  df <- data.frame(Group1_mean = round(dat$group_mean[dat$x == "group1"][1],2),
                  Group1_n = n,
                  Group1_sd = round(dat$sd_y[dat$x == "group1"][1],2),
                  Group2_mean = round(dat$group_mean[dat$x == "group2"][1],2),
                  Group2_n = n,
                  Group2_sd = round(dat$sd_y[dat$x == "group2"][1],2),
                  t_test = t_test, 
                  t.statistic = round(mod$statistic,2),
                  df = round(mod$parameter,2),
                  p.val = mod$p.value,
                  `95%CI` = paste0("[",paste0(round(mod$conf.int,2),collapse =","),"]"),
                  Cohen_d = round(cohen_d$estimate,2)) %>%
    tibble()
  
  # Rename some of the variables
  df <- rename(df, `95% CI` = `X95.CI`)
  
  # Create descriptives of the data
  data_descr <- paste0("Group1 mean = ",df$Group1_mean,", Group 2 mean = ",df$Group2_mean," \n" )
  
  # Create a descriptive of the model
  model_descr <- paste0("t(", df$df ,")= ",df$t.statis, ", p= ",df$p.val,", 95% CI", df$X95.CI,
                        "d= ", df$Coh_d)
  
  # Full descriptions
  full_desc <- paste0(data_descr, model_descr)
  description_list[[ii]] <- df
  
  # Plot the data
  plot_list[[ii]] <- dat %>%
    ggplot(aes(x = x, y = y)) +
    stat_summary(fun = "mean",
                geom = "bar",
                width = .6,
                color = "black",
                fill = "white") +
    geom_errorbar(aes(ymin=lower.CI, ymax=upper.CI), width=.2,
                  position=position_dodge(.9)) +
    theme_classic() +
    labs(title = paste0("Plot",ii),
         caption = full_desc) +
    coord_cartesian(ylim = c(group1_mean - 30 , group2_mean + 20))
  
  # Plot Residuals
  dat %>% 
    ggplot(aes(sample = resid)) + 
    stat_qq() + 
    stat_qq_line() 

}         


plot_list
do.call(rbind,description_list)
```

## Step 2: Review the t-test output
Custom code was written to produce the outputs of 10 t-test. The first 6 column represent information about the original data (descriptives) and the last 6 columns given information about the t-test (inferential). 

**Descriptives**: Let's begin with the descriptives, we see that there are two groups (Group1 and Group2)- these groups could mean anything such as sex (M,F), marital status (Y,N), employment (Y,N), education (Y,N) etc. What matters is that there are only two groups. The data below are expressed in **wide format**. Each group has a mean score for some outcome and we notice that for Group1, that outcome is the same (`101.1), however, for Group2, this outcome tends to increase by 1 for each iteration- this was made on purpose to compare the values of the inferential statistics across rows. Each group has the same sample size and a similar standard deviation. Thus, any changes in the inferential portion of the table below are strictly due to mean differences.

**Inferential**: Now this is the main output of the t-test. We see that each iteration used the same t-test (standard) and aside from the degrees of freedom (df), all other values for each column differ across rows. Let's start by explaining each one:
- `t.statistic`: This is essentially a ratio that tells you how big the difference between two group means is compared to the difference of their standard error. Therefore, the larger the **absolute value of the t statistic**, the more likely the means will be statistically different from each other. 
- `df`: This is the degrees of freedom. It is calculated as $`n_1`$ + $`n_2`$ -2. Since each iteration included the same sample size for both groups (both had 50 observations), the degrees of freedom stays constant. 
- `p.val`: This is the most important part of the output. It is a value (a proportion) that tells you whether or not you can reject the null hypothesis. The null hypothesis for this test is that mean differences are the same. Therefore, if you have a p-value that is smaller than 0.05, this means that we are less than 5% sure that the means are the same. This is so little certainty that instead we say this cannot be true- and since this cannot be true, the alternative we accept is that the means are different from each other. So the take home message is p >= 0.05 the means are the same and p < .05 the means are different. 
- `95% CI`: This is another way of expressing the p-value. If 0 is **not** between the two values (confidence intervals), then the means are significantly different from each other. \
- `Cohen's d`: This is the effect size, which is a standardized way of reporting just how different the means are from each other. 


| 10 t-test output |
|------------------|
| ![Screenshot 2025-04-12 at 2 22 37 PM](https://github.com/user-attachments/assets/53692e1a-06cd-44ee-bb0c-952cff6a248d)|

**Making sense of the table:** We see that as the mean of group 2 starts to increase, the t-statistic and Cohen's d also begins to increase. The p-value, on the other hand starts to get smaller. At row 4, we see that we have a significant mean difference (p < .05), when the mean of group 2 is 106 and group 1 is 101. This means when the mean difference is 5 units apart (the units of the outcome), then our statistics tells us they are meaningfully different. This is also when the 95% CI show two numbers in which 0 no longer passes through. The t-statistic is negative because it is comparing the mean of group1 to group2, and this mean is smaller than that of group2. In no way does negative mean smaller, an increasing negative t-statistic actually means there is more evidence that means are statistically significant from each other. When it comes to **how** different the means are from each other, we do not use their difference in their units, but instead rely on a standardized difference. This is where Cohen's d comes into play. Traditionally speaking, a small effect starts at 0.2, a medium effect begins at 0.5 and a large effect at 0.8. What is interesting from this example is that even in the first iteration, while not significant, there is a small effect size for mean differences between groups. This shows exactly how p-values are not everything and sometimes can be overrated. 