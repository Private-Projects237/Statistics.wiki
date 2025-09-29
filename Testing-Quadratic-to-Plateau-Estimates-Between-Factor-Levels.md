# Overview
Disclaimer! The following guide was created using simulated data and was not following any specific guide on the internet. In other words, this is something that I came up with that makes sense to me at face value, but since there is no specific guide to tie it back to, there is some uncertainty on whether the following information is fully accurate. Regardless of this limitation, the information has very good face validity- feel free to judge if you agree. Anyway, the goal will be to generate some dummy data and use bootstrapping to investigate whether or not the estimated parameters between two groups, specifically for the plateau and the value of x at the plateau, are different from each other using 95% confidence intervals. These confidence intervals represent the **difference**, they are not 95% confidence intervals of the estimates themselves.

**Disclaimer:** Unsure if any of the bootstrapping results still hold if there group sizes are different from each other. For this example our groups have the same sample size!

## Part 1: Generating the data

- I usually get annoyed with simulated data because it takes several lines of code to do it, luckily this did not come out that bad!

```
# Load in packages
library(tidyverse)
library(ggplot2)
library(nlraa) #SSquadp3xs
library(soiltestcorr) #boot_quadratic_plateau

# set seed
set.seed(123)

# Generate a dataset
corr_df <- soiltestcorr::data_test

# Create a grouping variable and scode for an effect
corr_df2 <- rbind(corr_df,corr_df)
corr_df2$group <- rep(c("group1", "group2"), each = nrow(corr_df))
corr_df2$RY <- ifelse(corr_df2$group  == "group2", corr_df2$RY - 20, corr_df2$RY)

# Add some noise to the data
corr_df2$RY <- corr_df2$RY + rnorm(n = nrow(corr_df2), mean = 0, sd = 3)

# Do some data inspection
aggregate(RY ~ group, corr_df2, mean)
aggregate(RY ~ group, corr_df2, sd)
cor(corr_df2$RY[corr_df2$group == "group1"], corr_df2$RY[corr_df2$group == "group2"])

# Plot the data
ggplot() +
  geom_point(data = corr_df2, aes(x = STV, y = RY, color = group), size = 2, alpha = 0.5) +
  geom_rug(alpha = 0.5, length = unit(2, "pt")) +
  theme_classic() + theme(legend.position="bottom") 
```

- Below we get a quick visualization of our data. We see that there is a nonlinear relationship between STV and RY and that it is nonlinear. To be more specific, we can see that there is pretty large increase in RY when STV is increasing from 0 to ~20, however after this there is essentially a flat line. This indicates to us that we should use a quadratic to plateau model. 
- Additionally we colored coded the dot based on group, and it seems pretty obvious by the plot that the value for STV at the join point is the same between groups but the plateau itself is not, where group1 produces a much larger plateau than group2.  

| Nonlinear Relationship Between STV and RY by Group |
|-------------------------------------------------|
| <img width="450" height="300" alt="Screenshot 2025-09-22 at 12 55 07 AM" src="https://github.com/user-attachments/assets/1e76d230-7f84-4fbe-acdf-0547e3a070df" /> |

## Part 2: Running Quadratic to Plateau Models Using `nls()` and `SSquadp3xs()`

- There are a few things occurring with the code below. First we are fitting quadratic to plateau models by using the `nls()` function. Additionally we can skip the headache of identifying starting values by using the `SSquadp3xs()` function from the 'nlraa' package.
- The model output produces some estimates that are interesting such as the y-intercept, the linear slope, and the value of predictor where the plateau occurs. 
- However, the model does not produce the quadratic term nor the level of the plateau (aka what is y at the plateau). Thus, we can use the custom function `quad_plat_fun()` to calculate this information from the estimates of the model.

```
# Run a quadratic to plateu model for each group (respectively)
grp1_mod <- nls(RY ~ SSquadp3xs(STV, a, b, jp), data = filter(corr_df2, group == "group1"))
grp2_mod <- nls(RY ~ SSquadp3xs(STV, a, b, jp), data = filter(corr_df2, group == "group2"))

# Calculate the quadratic term and the plateau
quad_plat_fun <- function(mod) {
  # Extract the coefficients from the model
  a <- coef(mod)[[1]]
  b <- coef(mod)[[2]]
  jp <- coef(mod)[[3]]
  # Calculate the quadratic term
  quad_term <- -0.5 * b / jp
  # Calculate the plateu value
  plateau_val <- a + b * jp + quad_term * jp^2 
  # Return a list of both values
  return(list(quad_term = quad_term, plateau_val = plateau_val))
}

# Save the plateau value
grp1_plateau <- quad_plat_fun(grp1_mod)$plateau_val
grp2_plateau <- quad_plat_fun(grp2_mod)$plateau_val

# Print out model information
summary(grp1_mod); quad_plat_fun(grp1_mod)$quad_term; grp1_plateau; 
summary(grp2_mod); quad_plat_fun(grp2_mod)$quad_term; grp2_plateau
```

- The output below shows estimates from the model and we are also showing in addition to that the calculated slope of the quadratic term and the level for the plateau. We did this for both groups and visually we can see that the join point seems to be the same between the two groups but the level of the plateau is worth investigating!


| Group 1 Model Output | Group 2 Model Output |
|----------------------|----------------------|
| <img width="495" height="325" alt="Screenshot 2025-09-22 at 1 24 07 AM" src="https://github.com/user-attachments/assets/e320ffeb-f1f1-452c-814f-1c7d7e42e34f" /> | <img width="495" height="325" alt="Screenshot 2025-09-22 at 1 24 24 AM" src="https://github.com/user-attachments/assets/bbe6c6a7-cbc4-49f4-b065-f71dfb803263" /> |

## Part 3: Visualizing the Fitted Values

- This is more optional but still good to know, we can use the `predict()` function on the models we generated to produce fitted values at specified level of the predictor STV. To do this we create a data frame with the levels of STD we want to predict from, and usually we want to have about 100 values to generate a smooth curve- we can do this using the `seq()` function. Afterwards we get the fitted values, save them within a dataset that contains the same levels of STV, and then that information can be plotted in `ggplot()` by using the `geom_line()` function. 

```
# Obtain fitted values for both models
newdata <- data.frame(STV = seq(0,60,length=100))
pred1 <- predict(grp1_mod, newdata = newdata)
pred2 <- predict(grp2_mod, newdata = newdata)

pred1data <- cbind(newdata, RY = pred1, group = "group1")
pred2data <- cbind(newdata, RY = pred2, group = "group2")
preddata <- rbind(pred1data, pred2data)

# Plot with ggplot
model_plot <- ggplot(corr_df2, aes(x = STV, y = RY, color = group)) +
  geom_point(alpha = .6) +
  geom_line(data = preddata, aes(x = STV, y = RY, color = group), size = 1, alpha = .7) +
  geom_rug(alpha = 0.5, length = unit(2, "pt")) +
  labs(title = "Simulated Data: Group Differences Using Quadratic to Plateau Models") +
  theme_classic() +
  theme(legend.position="bottom") 
```

| Visualizing the Fitted Values By Group |
|----------------------------------------|
| <img width="475" height="400" alt="Screenshot 2025-09-22 at 1 35 16 AM" src="https://github.com/user-attachments/assets/f52e3207-5ba2-473c-96d6-f22e553206b3" /> |

## Part 4: Hypothesis Testing with Bootstrapping Estimate Differences and 95% Confidence Intervals 

- There are two approaches laid down below. From the two, it seems that approach 2 is probably the best way to go. However, both approaches produced nearly the same results, so it really might not matter that much on which one is chosen. 


#### Approach 1

- The first approach is pretty straight forward, we separate the datasets by group and then we run the `boot_quadratic_plateau()` function on the dataset and the predictors of interest. Notice we are not using a model object as an input into this function. The output then a row of estimates from the model of each bootstrapped dataset that was specified in the 'n' argument. 
- After this is done, we take the corresponding estimates between the groups and take their difference, basically creating a vector of estimate differences, we do this for both the join point and the plateau.
- We then use the `quantile()` function on the difference and generate the values at the 5th and 95th percentile, essentially creating a 95% confidence interval. If the value 0 is not within this range, then we can say there is a significant difference!

```
# Approach 1, bootstrapping separately then taking the mean difference
boot_qp1 <- boot_quadratic_plateau(filter(corr_df2, group == "group1"), STV, RY, n=10000)
boot_qp2 <- boot_quadratic_plateau(filter(corr_df2, group == "group2"), STV, RY, n=10000)

# Visualize the distribution of the parameters
hist(boot_qp1$CSTV)
hist(boot_qp1$plateau)

# Obtain a vector of mean differences
cstv_diff_opt1 <- boot_qp1$CSTV - boot_qp2$CSTV
plateau_diff_opt1 <- boot_qp1$plateau - boot_qp2$plateau

# Get the 95% Quantiles
quantile(cstv_diff_opt1, c(.05, .50, .95))
quantile(plateau_diff_opt1, c(.05, .50, .95))

# Plot the difference histogram
plat1_plot <- data.frame(plateau=plateau_diff_opt1) %>%
  ggplot2::ggplot(aes(x = plateau))+
  geom_histogram(color = "grey25", fill = "#9de0bf", bins = 10) +
  labs(x = "Plateau Difference (Bootstrapping)") + theme_classic()
cstv1_plot <- data.frame(ctsv=cstv_diff_opt1) %>%
  ggplot2::ggplot(aes(x = ctsv))+
  geom_histogram(color = "grey25", fill = "#9de0bf", bins = 10) +
  labs(x = "CTSV Difference (Bootstrapping)") + theme_classic()

# Create one comprehensive plot
library(patchwork)
model_plot + cstv1_plot + plat1_plot 
```
- We can see from the output below that there is **no significant difference**  in 'CSTV' between groups but there is **a significant difference** between the plateau level! 

| 95% Quantile Results |
|----------------------|
| <img width="300" height="110" alt="Screenshot 2025-09-22 at 2 14 01 AM" src="https://github.com/user-attachments/assets/23af95c6-356e-4946-8207-bd10d929a93f" /> |


- Below is a plot if we want to visualize everything all at once as a plot rather than a table. This is good for educational purposes but overall a bit too much.


| Comprehensive Visualization of the Model and 95% CI from Bootstrapping |
|------------------------------------------------------------------------|
| <img width="800" height="400" alt="Screenshot 2025-09-22 at 2 17 00 AM" src="https://github.com/user-attachments/assets/33de3cb0-8642-4d96-9541-a32b77ba0960" /> |

#### Approach 2

- As mentioned, this approach is likely to be more accurate but it does require a bit of work. Essentially what we are doing is creating a custom function called `boot_diff()`, where we are splitting the data by two groups and then in those groups running a separate quadratic to plateau model using `nls()` with `SSQuadp3xs()`, obtaining the estimates, calculating the join point and the level of plateau, and then taking the difference.

- Honestly looking at the code I am having a hard time seeing what makes this so special lol- I think I need to revisit this on a later date. 


```
# Approach 2, bootstrapping the whole dataset together
library(boot)

# Define the function to compute CSTV and plateau differences
boot_diff <- function(data, indices) {
  # Resample the entire dataset
  resampled <- data[indices, ]
  
  # Split into groups
  dat1 <- resampled[resampled$group == "group1", ]
  dat2 <- resampled[resampled$group == "group2", ]
  
  # Initialize default values for failure cases
  jp_diff <- NA
  plateau_diff <- NA
  
  # Fit models with tryCatch to handle convergence errors
  tryCatch({
    # Fit quadratic-plateau model to each group with increased max iterations
    fit1 <- nls(RY ~ SSquadp3xs(STV, a, b, jp), data = dat1, control = nls.control(maxiter = 100))
    fit2 <- nls(RY ~ SSquadp3xs(STV, a, b, jp), data = dat2, control = nls.control(maxiter = 100))
    
    # Obtain the join point
    jp1 <- coef(fit1)[3]
    jp2 <- coef(fit2)[3]
    
    # Obtain the plateau value
    p1 <- quad_plat_fun(fit1)$plateau_val
    p2 <- quad_plat_fun(fit2)$plateau_val
    
    # Calculate differences
    jp_diff <- jp1 - jp2
    plateau_diff <- p1 - p2
  }, error = function(e) {
    # Return NA if fitting fails
    warning("nls failed to converge: ", e$message)
  })
  
  # Return a vector of differences
  return(c(jp_diff = jp_diff, plateau_diff = plateau_diff))
}

# Run bootstrapping
boot_result <- boot(data = corr_df2, statistic = boot_diff, R = 10000)

# Save the information of each model iteration into an object
plateau_diff_opt2 <- boot_result$t[,2]
cstv_diff_opt2 <- boot_result$t[,1]

# Create 95% confidence intervals from the output
quantile(cstv_diff_opt2, c(.05, .50, .95), na.rm = T)
quantile(plateau_diff_opt2, c(.05, .50, .95), na.rm = T)

# Create a plots from the distribution of the bootstrapping
plat2_plot <- data.frame(plateau=plateau_diff_opt2) %>%
  ggplot2::ggplot(aes(x = plateau))+
  geom_histogram(color = "grey25", fill = "#9de0bf", bins = 10) +
  labs(x = "Plateau Difference (Bootstrapping)") + theme_classic()
cstv2_plot <- data.frame(ctsv=cstv_diff_opt2) %>%
  ggplot2::ggplot(aes(x = ctsv))+
  geom_histogram(color = "grey25", fill = "#9de0bf", bins = 10) +
  labs(x = "CTSV Difference (Bootstrapping)") + theme_classic()

# Create one comprehensive plot
model_plot + cstv2_plot + plat2_plot 

```

