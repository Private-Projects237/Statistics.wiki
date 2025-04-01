# Overview

Here we will review to examples using dummy data to plot graphs with significant asterisk lines, which will make your plots much more informative. 

## Part 1: Contrasting the Levels of a Factor (Main Effect)

*Create the data*
```
### Part 1: Simulating Dummy Data (No Interaction)

library(lme4)
library(car)
library(emmeans)
library(ggplot2)
library(ggpubr)

set.seed(123)

# Create dummy data
n <- 30
data <- data.frame(
  subject = factor(rep(1:n, each = 3)),
  condition = factor(rep(c("baseline", "exercise", "sleep_deprivation"), times = n))
)

# Add outcome values
data$performance <- with(data,
                         70 +
                           ifelse(condition == "exercise", -5, ifelse(condition == "sleep_deprivation", -10, 0)) +
                           rnorm(nrow(data), 0, 4)
)

# Add some noise to the outcome
data$performance <- data$performance + rnorm(n=nrow(data), mean = 0, sd = 20)
```

| Dataset Description |
|---------------------|
| ![Screenshot 2025-03-31 at 7 43 29 PM](https://github.com/user-attachments/assets/135de49c-dec1-4417-8026-2e46192a51af) |

*Run a model and follow it with the Omnibus Test*
```
# Fit a simple model with only the main effect
model <- lmer(performance ~ condition + (1 | subject), data = data)

# Omnibust Test
Anova(model, type = "III")
```
| Omnibus Test|
|-------------|
| ![Screenshot 2025-03-31 at 7 48 59 PM](https://github.com/user-attachments/assets/d10f2241-11e1-40ed-828c-4bf8855aaa93) |

*Calculate the Estimated Marginal Means for Conditions and their pairwise comparison contrasts*
```
emm <- emmeans(model, ~ condition)
emm_df <- as.data.frame(emm)

contrasts <- contrast(emm, method = "pairwise", adjust = "tukey")
contrasts_df <- as.data.frame(contrasts)
summary(contrasts)
```

*Take the contrast information to create a dataset with asterisk information*
```
y.position = c(78, 80, 76) + 1.5 # Indicates the position of the lines/asterisks

pval_df <- data.frame(
  group1 = gsub(" ", "",sapply(str_split(contrasts_df$contrast, "-"), function(x) x[1])),
  group2 = gsub(" ", "",sapply(str_split(contrasts_df$contrast, "-"), function(x) x[2])),
  y.position = y.position,
  p.adj = contrasts_df$p.value
)

# Create a label that converts p-values into asterisks
pval_df$label <- cut(pval_df$p.adj,
                     breaks = c(0, 0.001, 0.01, 0.05, 1),
                     labels = c("***", "**", "*", "ns"))
```

| Contrast Output | Asterisk Dataframe |
|-----------------|--------------------|
| <img width="574" alt="Screenshot 2025-03-31 at 11 44 21 PM" src="https://github.com/user-attachments/assets/09ff1bf2-d44b-463a-b915-936c3c019840" /> | <img width="494" alt="Screenshot 2025-03-31 at 11 45 01 PM" src="https://github.com/user-attachments/assets/d51b1e26-6a53-4e9f-bdae-37e3200e178d" /> |

*Plot the data*
```
emm_df %>%
  ggplot(aes(x = condition, y = emmean)) +
  geom_point(size = 3) +
  geom_errorbar(aes(ymin = emmean - SE, ymax = emmean + SE), width = 0.2) +
  stat_pvalue_manual(pval_df,
                     label = "label",
                     tip.length = 0.01,
                     bracket.size = 0.5) +
  coord_cartesian(ylim = c(50, 82)) +
  labs(title = "Estimated Marginal Means with Significance",
       y = "Performance",
       x = "Condition") +
  theme_minimal() +
  coord_cartesian(ylim = c(48, 83))
```

| Plot with Asterisk Information |
|--------------------------------|
| <img width="584" alt="Screenshot 2025-03-31 at 11 46 17 PM" src="https://github.com/user-attachments/assets/7bcf2d80-e45c-46ea-aba8-58ab81f1e81a" /> |

## Part 2: Contrasting the Levels of a Factor within Another Factor (Interaction)

*Create the data*
```
set.seed(123)
library(lme4)
library(car)
library(emmeans)
library(ggplot2)
library(ggpubr)

# Simulate data
n <- 20
data <- expand.grid(
  subject = factor(1:n),
  stress = c("baseline", "exercise", "sleep_deprivation"),
  sex = c("M", "F")
)

# Add random performance values with some effects
data$performance <- with(data,
                         70 +
                           ifelse(sex == "F", 5, 0) +
                           ifelse(stress == "exercise", -10, ifelse(stress == "sleep_deprivation", -15, 0)) +
                           rnorm(nrow(data), 0, 5)
)
```
