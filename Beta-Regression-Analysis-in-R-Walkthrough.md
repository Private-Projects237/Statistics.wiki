# Overview
The goal of this wikipage is to analyze data using a univariate beta regression model. To do this we will be choosing the 'ReadingSkills' dataset from the 'betareg' package. We will analyze the data using the functions that we think are best, so basically taking the best aspects from the comprehensive [Beta Regression in R](https://github.com/Private-Projects237/Statistics/wiki/Beta-Regressions-in-R).

**Mixed models are not covered here but please do review in the link above since they are mentioned near the bottom!**

### Part 1: Getting to know our data
```
# Load in packages
library(tidyverse)
library(psych)

# Read in the data
data("ReadingSkills", package = 'betareg')

# Get to know our data
str(ReadingSkills)
contrasts(ReadingSkills$dyslexia) <- contr.treatment(2, base = 1) # Make dyslexia = 1
contrasts(ReadingSkills$dyslexia)
do.call(rbind, describeBy(ReadingSkills$accuracy, as.character(ReadingSkills$dyslexia)))
cor(ReadingSkills$iq, ReadingSkills$accuracy) %>% round(2)
filter(ReadingSkills, dyslexia == "no") %>% select(accuracy, iq) %>% cor() %>% round(2)
filter(ReadingSkills, dyslexia == "yes") %>% select(accuracy, iq) %>% cor() %>% round(2)
```

| Brief Data Description |
|------------------------|
| <img width="720" height="556" alt="Screenshot 2025-08-22 at 8 27 07 PM" src="https://github.com/user-attachments/assets/4761cc28-f3d5-4885-b4a5-a5b3fabfe33e" /> |

- The information above is pretty ugly but there are some important things to note:
    - There are 4 variables and 44 observations within the 'ReadingSkills' dataset
    - One variable 'accuracy1' is redundant and can be ignored
    - The variable 'dyslexia' is a factor and it is **effect coded**, if not noticed the interpretation of results could be completely off!
    - The response variable 'accuracy' is a proportion, making **beta regressions** viable.
    - There is a covariate present 'iq' and it is standardized (meaning it is centered already for us)
    - We change the contrast of 'dyslexia' to dummy coding, making the estimate be the effect of dyslexia
    - We see potentially mean differences in accuracy between children with (61%) and without dyslexia (90%)
    - There seems to be a decent relationship between 'iq' and 'accuracy' (r = 0.57), so that should be controlled for
    - Additionally, we can see that the correlations between 'iq' and 'accuracy' might differ between children with (r= -0.19) and without dyslexia (0.37).

### Part 2: Plotting Data Relationships 

```
# Load in package
library(ggplot2)
library(patchwork)

# Aesthetics (Leo version)
theme_clean <- function() {
  theme_minimal() +
    theme(legend.position = "bottom",
          panel.grid.minor = element_blank(),
          plot.title = element_text(hjust = 0.5))
}

# View the distribution of the probabilities by group
plot1 <- ggplot(ReadingSkills, aes(x = accuracy, fill = dyslexia)) +
  geom_histogram() +
  labs(title = "Accuracy (Proportion) Distribution by Dyslexia Status") +
  theme_clean()

# Generate a plot with all of this information
plot2 <- ggplot(ReadingSkills, aes(x = iq, y = accuracy, color = dyslexia)) +
  geom_point() +
  geom_smooth(method = "lm", se = F) +
  labs(title = "Relationsion between IQ and Reading Accuracy for\nDyslexic and non-Dyslexic Children") +
  theme_clean()

# Print out the plots
plot1 + plot2
```


| Descriptive Plots of Reading Skills |
|-------------------------------------|
| <img width="1094" height="582" alt="Screenshot 2025-08-22 at 8 36 04 PM" src="https://github.com/user-attachments/assets/31bf9c98-3442-458d-b3a7-1f638e7c11cc" /> |

- Here we have two plots that give us some meaningful information about our data. The plot to the left shows us the distribution of our outcome, which are proportions that represent accuracy. They are also color coded to give us information about whether or not the distribution varies by dyslexia status, and in our data it clearly does. Those without dyslexia tend to perform well, with several getting a perfect or near perfect score. For children with dyslexia the average looks to be closer to 60%. Additionally the distributions between the two groups look very different as well.
- For the second plot we are including the covariate 'iq'. We added some OLS regression lines into it using the `geom_smooth()` function within `ggplot()`. This was done for descriptive purposes, we can clearly see that these lines are not appropriate, however they do help us see that there is a possible interaction, where in children without dyslexia there is a positive relationship between 'iq' and 'accuracy' but this relationship is not present in children with dyslexia. This plot also shows what we already noticed from the first plot, that children without dyslexia did very well on the reading assessment, with most of them at the top while children with dyslexia were capped in performance around 75%.


### Part 3: Running a Beta Regression and Viewing the Beta Distribution

```
# Load in packages
library(betareg)

# Run a beta regression model
m1 <- betareg(accuracy ~ - 1 + dyslexia * iq,
              data = ReadingSkills,
              link = "logit")

# Model summary
print(m1)

# Extracting Mu and Phi from the model
mu_m1 <- round(plogis(coef(m1)[1:2]),2)
phi_m1 <- coef(m1)[5]

# We need this function to obtain shape parameters from our model's estimated mu and phi
muphi_to_shapes <- function(mu, phi) {
  shape1 <- mu * phi
  shape2 <- (1 - mu) * phi
  return(list(shape1 = shape1, shape2 = shape2))
}

# Calculating shape parameters from model estimates
shape1_m1 <- muphi_to_shapes(mu_m1, phi_m1)$shape1
shape2_m1 <- muphi_to_shapes(mu_m1, phi_m1)$shape2

# Ensure dyslexia is a factor with the desired order
ReadingSkills$dyslexia <- factor(ReadingSkills$dyslexia, levels = c("yes", "no"))

# Define the color palette to ensure consistency
colors <- c("no" = "#F8766D", "yes" = "#00BFC4")  # Default ggplot2 colors or customize as needed

# plot the beta distributions
ggplot(ReadingSkills, aes(x = accuracy)) +
  geom_histogram(aes(color = dyslexia, fill = dyslexia), alpha = 0.5) +
  geom_function(fun = dbeta, args = list(shape1 = shape1_m1[1], shape2 = shape2_m1[1]),
                aes(color = "yes"), 
                linewidth = 1) +
  geom_function(fun = dbeta, args = list(shape1 = shape1_m1[2], shape2 = shape2_m1[2]),
                aes(color = "no"), 
                linewidth = 1) +
  scale_color_manual(values = colors, name = "dyslexia") +
  scale_fill_manual(values = colors, name = "dyslexia") +
  theme_clean() +
  labs(title = "Beta Distributions For Each Level of dyslexia (Phi is constant)",
       x = "Proportion",
       y = NULL,
       color = "dyslexia",
       fill = "dyslexia")
```

| Estimated Beta Distributions From the Beta Model |
|--------------------------------------------------|
| <img width="917" height="548" alt="Screenshot 2025-08-22 at 8 47 04 PM" src="https://github.com/user-attachments/assets/8adedaff-acda-45f6-9efb-f0ed100dc82f" /> |

- This section is not very important and can be skipped during the analysis part, the main purpose is to show that the mean ($`\mu`$) and $`\phi`$ values that are estimated from the model can be used to construct the beta distributions that the model is using to calculate means. Here we can see how the model is really able to capture both distributions even though they look very different from each other. 
- Additionally, to make this work correctly we will need to specify a beta regression that has its **intercept suppressed**. Doing this has pros and cons. The pros are that from our model output we can obtain the expected means (as logits) for each of the levels of our factors (dyslexia vs no dyslexia). The con however is that the significance tests that come with it are meaningless. 
- All we need to do is update the model and tell it to introduce the intercept which will make the model interpretable, but first let's see how well the model performed.

### Part 4: Model 1 Performance Diagnoses

```
# Add a subject variable (it is needed for the function to work)
ReadingSkills$subject <- 1:nrow(ReadingSkills)

# Create a function that will generate 4 diagnostic plots
diagnostic_beta_plots <- function(model, data) {
  
  # Using inputs to generate m_diagnostics
  m_diagnostics <- data
  m_diagnostics$subj_index <- as.numeric(factor(data$subject))
  m_diagnostics$fitted <- qlogis(fitted(model))
  m_diagnostics$residual <- residuals(model, type = "sweighted2")
  m_diagnostics$leverage <- hatvalues(model)
  m_diagnostics$cooks_distance <- cooks.distance(model)
  
  # Create a plot looking at fitted vs residuals
  plot1 <- m_diagnostics %>%
    ggplot(aes(x = fitted, y = residual, color = dyslexia)) +
    geom_point(size = 2) +
    labs(title = "(a) Constant variance",
         x = "Fitted values (logit scale)",
         y = "Std. weighted residuals 2",
         color = NULL) +
    theme_clean() 
  
  # Create a plot looking at the normality of the residuals
  plot2 <- m_diagnostics %>%
    arrange(residual) %>%
    mutate(n = n(),  # Number of rows
           p = (row_number() - 0.5) / n,
           z_scores = qnorm(p)) %>%
    ggplot(aes(x = z_scores, y = residual)) +
    geom_point() +
    geom_abline(intercept = 0, slope = 1, color = "black", linetype = "dashed") +
    labs(title = "(b) Normality of residuals",
         x = "Normal quantities",
         y = "Std. Weighted residuals 2") +
    theme_clean() 
  
  # Create a plot of influential cases using Cook's Distance
  y_int <- 0
  
  plot3 <- m_diagnostics %>%
    mutate(x = 1:nrow(.)) %>%
    ggplot(aes(x = x, y = cooks_distance)) +
    geom_point() +
    geom_hline(yintercept = y_int, linetype = "dashed", color = "black") + # reference 
    geom_segment(aes(x = x, xend = x, y = y_int, yend = cooks_distance), color = "blue", alpha = .7) +
    geom_hline(aes(yintercept = 4/length(x)), linetype = "dashed", color = "red") +
    geom_text(aes(label = subj_index), nudge_y = .01, size = 3) +
    labs(title = "(c) Influential observations",
         x = "Observation number",
         y = "Cook's distance") +
    theme_clean()
  
  # Create a plot for correlated errors
  plot4 <- m_diagnostics %>%
    ggplot(aes(x = subj_index, y = residual, group = subj_index)) +
    geom_point() +
    geom_line() +
    geom_hline(yintercept = 0, color = "black") + 
    labs(title = "(d) Correlated errors",
         x = "Subject ID",
         y = "Std. weighted residuals 2") +
    theme_clean()
  
  # Showcase all the plots at once
  (plot1 + plot2)/(plot3 + plot4)
}

# Obtain diagnostics on our first beta model
diagnostic_beta_plots(m1, ReadingSkills)
```

| Model 1 Diagnostic Plots |
|--------------------------|
| <img width="1072" height="598" alt="Screenshot 2025-08-22 at 8 54 18 PM" src="https://github.com/user-attachments/assets/aa596214-a5be-41d4-83a0-96adc27114ba" /> |

- **Plot a**: This plot shows that we do have some **heteroskedasticity**, mainly because we see that the spread of errors differs depending on the levels of the fitted values (ex: residuals on the left side are closer together while those on the right are much farther spread apart). 
- **Plot b**: The distribution appears to be normal with the exception of one data point on the left which is a bit off compared to the rest.
- **Plot c**: Here we see that we have influential observations, especially for subject 6 and subject 24.
- **Plot d**: This graph is not very meaningful since we do not have nested data- therefore here we see a single residual for each subject- nothing to interpret.   

### Part 5: Creating Beta Models with Specified $`\Phi`$ Predictors 
```
# Generate new models with specified phi
m2 <- update(m1, . ~ . | dyslexia)
m3 <- update(m2, . ~ . | . + iq)
m4 <- update(m3, . ~ . | . + dyslexia*iq)

# Model comparison
library(lmtest)
lrtest(m1, m2, m3, m4)

#Print out precision component of the best model
library(parameters)
model_parameters(m3, component = "precision")
``` 

| Beta Model Comparisons (Likelihood Ratio Test) | Precision Component of Model 3 (Log) |
|------------------------------------------------|--------------------------------------|
| <img width="628" height="251" alt="Screenshot 2025-08-22 at 9 05 12 PM" src="https://github.com/user-attachments/assets/c596a0c6-f89a-4231-903b-94526d4ce9c3" /> |  <img width="554" height="168" alt="Screenshot 2025-08-22 at 9 09 57 PM" src="https://github.com/user-attachments/assets/55439226-9213-4a7c-909e-ad13dd8c3da7" /> |

- Due to the **heteroskedasticity** seen from the model diagnostic of m1, we can begin to address that by specifying variables into the $`\phi`$ part of the model, which related to precision. 
- Here we are comparing 4 beta models against each other- their specifications are available in the table above. From the four models, model #3 appears to be the best one. This model estimates two additional parameters which include 'dyslexia' and 'iq' to predict precision ($`\phi`$). 
- When inspecting the **precision component** of the model (which is interpretable since we left the y-intercept there alone), we see that both 'dyslexia' and 'iq' are related to precision (how spread the variance is). For example, it states that children without dyslexia lead to lower precision (more variance) and that having a higher 'iq' leads to better precision (less variance). 


### Part 6: Model 3 Performance Diagnoses

```
# Check model diagnostics
diagnostic_beta_plots(m3, ReadingSkills)
```

| Model 3 Diagnostic Plots |
|--------------------------|
| <img width="1013" height="588" alt="Screenshot 2025-08-22 at 9 17 59 PM" src="https://github.com/user-attachments/assets/eb723326-d7a0-4f4c-b2ea-a0b57bddd5e4" /> |

- **Plot a**: Here we see that the spread of the residuals appears to be similar across the levels of fitted values, with maybe the exception in the very large logits (3.5 +). Overall this is much improvement compared to the previous model.
- **Plot b**: Here we see that the residuals overall look normally distributed but there might be one or two outliers present in the right side of the plot.
- **Plot c**: This part is concerning cause there appears to be two observations that look to be like outliers according to cook's distance. 
- **Plot d**: As before this plot does not really serve a purpose for this data.

### Part 7: Visualizing Our Outliers From Model 3
```
# Generate fitted values for a new dataset
pred_grid <- expand.grid(
  iq = seq(min(ReadingSkills$iq), max(ReadingSkills$iq), length.out = 100),
  dyslexia = ReadingSkills$dyslexia
) %>% unique()

# Obtain the fitted values from the simulated data 
pred_grid$fitted <- predict(m3, pred_grid, type = "response")

# Futher investigate outliers
ReadingSkills2 <- ReadingSkills %>%
  mutate(cooks_distance = cooks.distance(m3),
         cook_outlier = ifelse(cooks_distance > 4/nrow(.), "Outlier", "Non-Outlier"))

# Generate a plot with the outliers and fitted values
ggplot() +
  geom_line(data = pred_grid, aes(x = iq, y = fitted, color = dyslexia), linewidth = 1) +
  geom_point(data = ReadingSkills2, 
             aes(x = iq, y = accuracy, color = dyslexia, 
                 shape = interaction(cook_outlier, dyslexia), 
                 size = ifelse(cook_outlier == "Outlier", 4, 2.5)), alpha = 0.8) +
  scale_shape_manual(name = "Status", values = c("Non-Outlier.no" = 16, "Outlier.no" = 17, 
                                                 "Non-Outlier.yes" = 1, "Outlier.yes" = 2)) +
  scale_color_manual(name = "Dyslexia", values = c("yes" = "red", "no" = "lightblue")) +
  scale_size_identity() +
  geom_text(data = subset(ReadingSkills2, cook_outlier == "Outlier"),
            aes(x = iq, y = accuracy, label = round(cooks_distance, 3)), 
            vjust = -1, size = 3) +
  labs(title = "Accuracy and IQ by Dyslexic Status\n(Including Cook's Distance Outliers)",
       x = "IQ",
       y = "Accuracy (Proprotion)") +
  ylim(.45, 1.05) +
  theme_clean()
```

| Visualizing Outliers of Model 3 |
|---------------------------------|
| <img width="951" height="581" alt="Screenshot 2025-08-22 at 9 26 28 PM" src="https://github.com/user-attachments/assets/0f74fa1e-f549-4509-8ebf-f27b1e141568" /> |

- This code is a bit overkill but it came out nice and it is really useful. We can see the fitted values for both children with dyslexia and those without, which is much nicer and appropriate than the one generated using OLS for the descriptives. We can also see which data points are considered to be potential outliers and from which group they are coming from. Most are coming from the children without dyslexia and visually they look to be outliers due to how far away they are from the fitted value. The one outlier for children with dyslexia seems fine though, at least visually. 

### Part 8: Sensitivity Analysis

```
# Sensitivity analysis (remove outliers)
ReadingSkills_42 <- filter(ReadingSkills, !subject %in% c(24, 32))
ReadingSkills_40 <- filter(ReadingSkills, !subject %in% c(8, 19, 24, 32))

# Re run the models
m3_42_sen <- update(m3, data = ReadingSkills_42)
m3_40_sen <- update(m3, data = ReadingSkills_40)

# Comparing model differences
logLik(m3); logLik(m3_42_sen); logLik(m3_40_sen)
AIC(m3, m3_42_sen, m3_40_sen)
BIC(m3, m3_42_sen, m3_40_sen)

# Compare estimate sig after reinstating the intercept
m3_intercept <- update(m3, .~. +1)
m3_42_sen_intercept <- update(m3_42_sen, .~. +1)
m3_40_sen_intercept <- update(m3_40_sen, .~. +1)

# Compare results for fixed effects
library(parameters)
model_parameters(m3_intercept, component = "condition")
model_parameters(m3_42_sen_intercept, component = "condition")
model_parameters(m3_40_sen_intercept, component = "condition")
```

| Sensitivity Analysis Results |
|------------------------------|
| <img width="814" height="634" alt="Screenshot 2025-08-22 at 9 30 48 PM" src="https://github.com/user-attachments/assets/f5b0a118-c30f-4720-9a0f-25b773bcc68a" />  |

- Due to the **outliers** that were present in the diagnostic plots of model 3, one thing we can do is to test whether or not they play a role in the significance of our estimates. Essentially, we want to know if their presence in anyway are biasing our results. To investigate this we create two additional models that removed two or all four of the flagged outliers. Then we compared the significance of the fixed effects for the mean ($`\mu`$) across models. 
- Since we care about the significance of the main effects, we reintroduced the y-intercept for all the models! From the table above we see that the main effect of dyslexia and the interaction remains significant across all three models. However, we do see that when outliers are removed, we get a main effect of 'iq'. 
- Personally I don't care that much about a main effect of 'iq' since it gets qualified by the interaction regardless, therefore I think it is okay to leave the outliers in the data and chose it as our final model.

### Part 9: Correct $`\mu`$ Link Function Specification
```
# Checking if the mu link function is appropriate
m3_check <- update(m3, . ~ . + I(predict(m3, type = "link")^2) ) 
lrtest(m3, m3_check)
```

| Model Comparison to Fitted Values^2 (Link) Model |
|--------------------------------------------------|
| <img width="562" height="157" alt="Screenshot 2025-08-22 at 9 54 06 PM" src="https://github.com/user-attachments/assets/ea3f45ac-f242-44e7-8d1d-3e9d78a83444" /> |

- Before we solidify that this is the correct specification of our final model, we need to make sure that the link function chosen for this model is appropriate. The best way to do this is to update the model with a predictor that represents the fitted values of m3 squared in the original link function scale (in our case that's logit).  
- We can then compare the fit of these two models using a likelihood ratio test (LRT) with the `lrtest()` function. 
- The table shows that there is no significant difference between the two, which means that the link function specified is appropriate!

### Part 10: Cheesing with the $`\mu`$ and $`\phi`$ links
```
# Cheesing to see if changing mu link function improves fit (to model 1)
mu_links <- c("logit", "probit", "cloglog", "cauchit", "loglog")
phi_links <- c("identity", "log", "sqrt")

# All models into a list
all_m <- list(m1, m2, m3)
mu_model_metrics <- list()
phi_model_metrics <- list()

for(ii in 1:length(all_m)) {
  # Identify model fit by varying link functions
  mu_link_metrics <- sapply(mu_links, 
         function(x) rbind(
           logLik(update(all_m[[ii]], link = x)),
           AIC(update(all_m[[ii]], link = x)),
           BIC(update(all_m[[ii]], link = x))
         ))
  # Save results within a list
  mu_model_metrics[[ii]] <- cbind(
    metrics = c("Log-Likehood", "AIC", "BIC"),
    round(mu_link_metrics,2))
  
  if(ii <= 3) {
    phi_link_metrics <- sapply(phi_links, 
                              function(x) rbind(
                                logLik(update(all_m[[ii]], link.phi = x)),
                                AIC(update(all_m[[ii]], link.phi = x)),
                                BIC(update(all_m[[ii]], link.phi = x))
                              ))
    # Save results within a list
    phi_model_metrics[[ii]] <- cbind(
      metrics = c("Log-Likehood", "AIC", "BIC"),
      round(phi_link_metrics,2))
  }
  
}

# Print out model metrics
mu_model_metrics
phi_model_metrics
```

| $`\mu`$ Link Function Updates Model Fit | $`\phi`$ Link Function Updates Model Fit |
|-----------------------------------------|------------------------------------------|
| <img width="586" height="347" alt="Screenshot 2025-08-22 at 10 04 38 PM" src="https://github.com/user-attachments/assets/466c099d-2e76-4f05-8c7f-3a3980f4951e" /> | <img width="526" height="347" alt="Screenshot 2025-08-22 at 10 04 58 PM" src="https://github.com/user-attachments/assets/3906c71b-92fc-4056-8597-5e3a65ddacda" /> |

- This also a bit overkill but we can technically specify all three models (m1, m2, m3) to each one have different link functions for both $`\mu`$ and $`\phi`$. This can be very useful sometimes because it could be possible that specifying for $`\phi`$ may not be needed if a different link function was specified, which could save degrees of freedom.
- For our purposes, we can see three different model fit indices (Log-likelihood, AIC, BIC) for all models when specified with these different link functions. Overall the impression is that changing these have no meaningful impact on how well our model performs. 
- With this last check, we can confidently interpret the results of our final model as the best model.



