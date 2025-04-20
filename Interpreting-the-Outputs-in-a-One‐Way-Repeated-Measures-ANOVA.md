# Overview
We will be generating three datasets, each different in their own way and then interpreting the output from the one-way repeated measures ANOVA.

## Part 1: Generating the data
```
# Load in packages
library(tidyverse)
library(ggplot2)

# Generate datasets
dat1 <- data.frame(
  Subject = 1:10,
  Time1 = c(50, 52, 48, 55, 53, 49, 51, 54, 50, 52),
  Time2 = c(65, 68, 63, 70, 66, 64, 67, 69, 65, 68),
  Time3 = c(80, 82, 78, 85, 81, 79, 83, 84, 80, 82)
)

dat2 <- data.frame(
  Subject = 1:10,
  Condition1 = c(300, 310, 295, 305, 308, 302, 298, 315, 303, 307),
  Condition2 = c(298, 312, 300, 306, 309, 301, 297, 314, 304, 308),
  Condition3 = c(302, 308, 297, 304, 310, 300, 296, 316, 305, 309)
)

dat3 <- data.frame(
  Subject = 1:10,
  Control = c(70, 72, 68, 75, 71, 69, 73, 74, 70, 72),
  TherapyA = c(60, 62, 58, 65, 61, 59, 63, 64, 60, 62),
  TherapyB = c(58, 61, 57, 64, 60, 58, 62, 63, 59, 61)
)

# Convert data to long format
dat1L <- dat1 %>%
  pivot_longer(-Subject, names_to = "Time", values_to = "Value") 
dat2L <- dat2 %>%
  pivot_longer(-Subject, names_to = "Condition", values_to = "Value")
dat3L <- dat3 %>%
  pivot_longer(-Subject, names_to = "Therapy", values_to = "Value") 
```
## Part 2: Visualizing the Repeated Measure Factor Influence
```
## Visualize the data 
dat1L %>%
  ggplot(aes(x= Time, y = Value)) +
  geom_jitter(size = .5, position = position_dodge2(width = .2)) +
  stat_summary(fun = "mean", geom = "point", size = 5, shape = 13) +
  stat_summary(fun.data = mean_cl_boot , geom = "errorbar", width = .2) +
  theme_classic()

dat2L %>%
  ggplot(aes(x= Condition, y = Value)) +
  geom_jitter(size = .5, position = position_dodge2(width = .2)) +
  stat_summary(fun = "mean", geom = "point", size = 5, shape = 13) +
  stat_summary(fun.data = mean_cl_boot , geom = "errorbar", width = .2) +
  theme_classic()

dat3L %>%
  ggplot(aes(x= Therapy, y = Value)) +
  geom_jitter(size = .5, position = position_dodge2(width = .2)) +
  stat_summary(fun = "mean", geom = "point", size = 5, shape = 13) +
  stat_summary(fun.data = mean_cl_boot , geom = "errorbar", width = .2) +
  theme_classic()
```
| Dataset 1 | Dataset 2 | Dataset 3 |
|-----------|-----------|-----------|
| <img width="547" alt="Screenshot 2025-04-20 at 4 51 40 PM" src="https://github.com/user-attachments/assets/db697266-fae9-41b0-8262-ff9863e7151c" /> |  <img width="547" alt="Screenshot 2025-04-20 at 4 51 56 PM" src="https://github.com/user-attachments/assets/1a06c846-551a-4304-bf06-7364b820b757" />  | <img width="547" alt="Screenshot 2025-04-20 at 4 52 09 PM" src="https://github.com/user-attachments/assets/919d7d61-85e6-4c02-9b9b-a002f6fb89ef" /> |

## Part 3: Run the Custom One-Way Repeated Measures ANOVA
Visit here to get the function: [Math Underlying a one‐way repeated measures ANOVA](https://github.com/Private-Projects237/Statistics/wiki/Math-Underlying-a-one%E2%80%90way-repeated-measures-ANOVA)

```
Comprehensive_one_way_repeated_ANOVA(dat1L$Subject, dat1L$Value, dat1L$Time)$Anova_Table
Comprehensive_one_way_repeated_ANOVA(dat2L$Subject, dat2L$Value, dat2L$Condition)$Anova_Table
Comprehensive_one_way_repeated_ANOVA(dat3L$Subject, dat3L$Value, dat3L$Therapy)$Anova_Table
```

| `Comprehensive_one_way_repeated_ANOVA()` Output |
|-------------------------------------------------|
|  <img width="697" alt="Screenshot 2025-04-20 at 4 54 13 PM" src="https://github.com/user-attachments/assets/9feece40-82c5-4a3c-a52d-db6f5124186b" /> |

**Dataset1:** This dataset was designed to have a huge effect of time. We can see this by taking the SS for Time (within) and dividing it by the total SS (4500.07/4635.37 = 97.1% of the total variance). The residual (Error; 0.13%) and Between-Subjects SS (2.8%) are both insanely small, which makes sense since these plus the SS of time must add up to 100% of the variance. This this is an example where subjects are **strongly** affected by the repeated measure  factor and also do not vary much amongst each other- subjects tend to perform similarly.

**Dataset2:** This dataset was designed to have a huge effect of the between subject 'factor'. It is in quotation marks since this factor is derived from how similar/different subjects respond from each other in general. In this case we see that between-subjects explains 940.30/982 = 95.7% of the variance. Additionally, and expectedly, time (within; 0.2%) and residual (Error; 4.1%) explain very little of the variance. Thus, we should not expect that the repeated measure factor has essentially any meaningful effect on the outcome, aka this indicates that performance (in terms of group performance) **remained stable over time**. Also having a large between-group SS indicates that there is a lot of **individual differences**.

**Dataset3:** This dataset is essentially a weaker version of dataset1. For the most part, we can see that a high percentage of the variability is being explained by the time (within; 84.5%) factor. The remaining variance is greatly explained by the between subjects factor (15.4%) and very little by the residual (0.07%). This indicates that the factor of time, or the repeated measures factor has a strong effect on the outcome and that there is some variation in performance between the subjects in the sample. 

