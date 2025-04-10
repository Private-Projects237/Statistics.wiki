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
y.position = c(82, 85, 78) # Indicates the position of the lines/asterisks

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
  geom_errorbar(aes(ymin = lower.CL, ymax = upper.CL), width = 0.2) +
  stat_pvalue_manual(pval_df,
                     label = "label",
                     tip.length = 0.01,
                     bracket.size = 0.5) +
  labs(title = "Estimated Marginal Means with Significance and 95% CI",
       y = "Performance",
       x = "Condition") +
  theme_minimal() +
  coord_cartesian(ylim = c(45, 88))
```

| Plot with Asterisk Information |
|--------------------------------|
| <img width="573" alt="Screenshot 2025-04-09 at 11 48 20 PM" src="https://github.com/user-attachments/assets/51491c70-a929-4cc8-9405-c017f388276b" />|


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

| Data Description |
|------------------|
| <img width="477" alt="Screenshot 2025-03-31 at 11 50 21 PM" src="https://github.com/user-attachments/assets/f661d007-2f87-448f-942b-7c35d7776354" /> |

*Run a model and follow it with the Omnibus Test*


```
# Fit mixed model
model <- lmer(performance ~ stress * sex + (1 | subject), data = data)

# Omnibus Test
Anova(model, type = "III")
```

| Omnibus Test (not significant but who cares) |
|---------------------------------------------|
|  <img width="509" alt="Screenshot 2025-03-31 at 11 52 04 PM" src="https://github.com/user-attachments/assets/1648dc6d-61ee-47ea-9099-8ea5da0c1b73" /> |


*Calculate the Estimated Marginal Means for Conditions and their pairwise comparison contrasts*

```
emm <- emmeans(model, ~ stress | sex)
emm_df <- as.data.frame(emm)

contrasts <- contrast(emm, method = "pairwise", adjust = "tukey")
contrasts_df <- as.data.frame(contrasts)
```

*Take the contrast information to create a dataset with asterisk information*
```
y.position = c(74, 76, 63, 78, 80, 70)  # adjust above highest mean

pval_df <- data.frame(
  mod = as.character(contrasts_df[[2]]),
  group1 = gsub(" ", "",sapply(str_split(contrasts_df$contrast, "-"), function(x) x[1])),
  group2 = gsub(" ", "",sapply(str_split(contrasts_df$contrast, "-"), function(x) x[2])),
  y.position = y.position,
  p.adj = contrasts_df$p.value
)

# Rename the mod to the name of the actual moderator
names(pval_df)[1] <- names(emm_df)[2]

# Turn into asterisks if preferred
pval_df$label <- cut(pval_df$p.adj,
                     breaks = c(0, 0.001, 0.01, 0.05, 1),
                     labels = c("***", "**", "*", "ns"))
```

| Contrast Output | Asterisk Dataframe |
|-----------------|--------------------|
| <img width="577" alt="Screenshot 2025-04-01 at 12 10 36 AM" src="https://github.com/user-attachments/assets/a5397020-3584-4643-9f82-c20b465776c7" /> |  <img width="510" alt="Screenshot 2025-04-01 at 12 11 05 AM" src="https://github.com/user-attachments/assets/61cd9ff6-4552-4c7c-a171-b480adfca883" /> |

*Plot the data*
```
emm_df %>%
  ggplot(aes(x = stress, y = emmean, color = sex, group = sex)) +
  geom_point(position = position_dodge(0.3), size = 3) +
  geom_errorbar(aes(ymin = lower.CL, ymax = upper.CL), 
                width = 0.2, position = position_dodge(0.3)) +
  facet_wrap(~ sex) +
  stat_pvalue_manual(pval_df, 
                     label = "label", 
                     tip.length = 0.01,
                     bracket.size = 0.5,
                     inherit.aes = FALSE) +
  labs(title = "Estimated Marginal Means with Significance and 95% CI",
       y = "Performance",
       x = "Stress Condition") + 
  coord_cartesian(ylim = c(50, 80)) +
  theme_classic()
```

| Plot with Asterisk Information |
|--------------------------------|
|  <img width="573" alt="Screenshot 2025-04-09 at 11 53 36 PM" src="https://github.com/user-attachments/assets/4bb45182-539c-4955-b447-02ac147f61e3" /> |



