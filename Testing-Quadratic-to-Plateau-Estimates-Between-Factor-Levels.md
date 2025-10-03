# Overview
Here we will be constructing datasets that support the **deficit** and **lag** models. Essentially, the focus is on the relationship between our predictor ('x') and the outcome ('y') between two groups. We will be running quadratic to plateau models, which are a type of nonlinear relationships (nlr). What makes nlr tricky is that we are estimating variables not present in the data and we need to specify reasonable starting values for each one to get the model to converge. The `gnls()` function from the 'nlme' package is pretty good at specifying these types of models with the inclusion of the group factor. Within these models we use the `SSquadp3xs()` function from the 'nlraa' package to run the quadratic to plateau model. 

A main emphasis in this guide is the calculation and testing of the level of plateau, which is not estimated by the model. We can use a formula to calculate it ourselves, and then take the difference between the two groups, however getting its standard error is trickier. Below we use two different approaches to test this, the first is to calculate the standard error of this difference using the delta method and the second is to use bootstrapping. We see that the results from both give comparable results which is good. To review the delta method or bootstrapping see the following guides:

- [Delta Method for Calculating Standard Errors in R](https://github.com/Private-Projects237/Statistics/wiki/Delta-Method-for-Calculating-Standard-Errors-in-R)
- [Introduction into bootstrapping in R](https://github.com/Private-Projects237/Statistics/wiki/Introduction-into-bootstrapping-in-R)


# Part 1: Generating the Datasets
```
# Load in packages
library(tidyverse)
library(ggplot2)
library(nlraa) #SSquadp3xs

####
####### Generate two datasets
####

# Set seed
set.seed(123)

# First dataset, groups have the same joint point but different levels of plateu
n1 <- 250
n2 <- 50
sig = 7

# Create our x values 
x1 <- seq(from = 0, to = 100, length.out = n1)
x2 <- seq(from = 0, to = 100, length.out = n2)

# Set the parameters for the data creation (two models and two groups)
da1 <- 60; da2 <- 26; la1 <- 60; la2 <- 18; # Specify intercepts
db1 <- 2.2; db2 <- 2.4; lb1 <- 2.2; lb2 <- 2.8 # Specify slopes
jp1 <- 60; jp2 <- 80 # Specify jp

# Create a custom function to geneate a linear to quadratic plateu 
qp <- function(x, a, b, jp) {
  c <- -0.5 * b / jp
  if_else(condition = x < jp,
          true  = a + (b * x) + (c * x * x),
          false = a + (b * jp) + (c * jp * jp))
}

# Create our fitted values plus random noise
y1 <- qp(x1, da1, db1, jp1) + rnorm(n1, mean = 0, sd = sig)
y2 <- qp(x2, da2, db2, jp1) + rnorm(n2, mean = 0, sd = sig)
y3 <- qp(x1, la1, lb1, jp1) + rnorm(n1, mean = 0, sd = sig)
y4 <- qp(x2, la2, lb2, jp2) + rnorm(n2, mean = 0, sd = sig)

# Create a dataset
dat <- data.frame(x = c(x1, x2, x1, x2),
                  y = c(y1, y2, y3, y4),
                  group = c(rep("group1", n1), rep("group2", n2),
                            rep("group1", n1), rep("group2", n2)),
                  pattern = c(rep("deficit", n1 + n2), rep("lag", n1 + n2)))

# Aesthetics (Leo version)
theme_clean <- function() {
  theme_minimal() +
    theme(legend.position = "bottom",
          panel.grid.minor = element_blank(),
          plot.title = element_text(hjust = 0.5))
}


# Plot the fitted values + error
ggplot(dat, aes(x = x, y = y, color = group)) +
  geom_point() +
  facet_wrap(~pattern) +
  theme_clean()
```

| Visualizing the deficit and lag datasets |
|------------------------------------------|
| <img width="850" height="550" alt="Screenshot 2025-10-03 at 4 17 39 PM" src="https://github.com/user-attachments/assets/1ca3b922-f869-493b-a330-81004e4493c4" /> |


# Part 2: Fitting the Quadratic to Plateau Models
```
####
####### Fit two Quadratic to Plateau Models using `gnls()`
####

# Seperate the datasets
def <- filter(dat, pattern == "deficit")
lag <- filter(dat, pattern == "lag")

# Make sure the groups are factors
def$group <- factor(def$group)
lag$group <- factor(lag$group)

# Fit two models that suppress the intercept (estiamte all means)
library(nlme)
gnls.def.m1 <- gnls(y ~ SSquadp3xs(x, a, b, jp),
                    data = def,
                    start = list(a = c(da1, da2), 
                                 b = c(db1, db2), 
                                 jp = c(jp1, jp1)), 
                    params = list(a ~ group - 1, b ~ group - 1, jp ~ group - 1))

gnls.lag.m1 <- update(gnls.def.m1, 
                      data = lag,
                      start = list(a = c(la1, la2), 
                                   b = c(lb1, lb2), 
                                   jp = c(jp1, jp2)))

# Update the models to calculate effects (estimate mean difference)
gnls.def.m2 <- update(gnls.def.m1, params = list(a ~ group, b ~ group, jp ~ group))
gnls.lag.m2 <- update(gnls.lag.m1, params = list(a ~ group, b ~ group, jp ~ group))
```


# Part 3: Plot the Fitted Values

```
# Generate the predicted values from the models
newdata <- data.frame(x = seq(0, 100,length=100),
                      group = c("group1", "group2"))

newdata$fit.def <- predict(gnls.def.m1, newdata = newdata)
newdata$fit.lag <- predict(gnls.lag.m1, newdata = newdata)

# Create a caption from the model output
def.grp.coef <- round(coef(gnls.def.m1),2)
def.cap <- paste0("Group1: intercept = ",def.grp.coef[1], "; slope = ", def.grp.coef[3], "; jp = ", def.grp.coef[5], "; n = ",n1,
                  "\nGroup2: intercept = ",def.grp.coef[2], "; slope = ", def.grp.coef[4], "; jp = ", def.grp.coef[6], "; n = ",n2," ")

lag.grp.coef <- round(coef(gnls.lag.m1),2)
lag.cap <- paste0("Group1: intercept = ",lag.grp.coef[1], "; slope = ", lag.grp.coef[3], "; jp = ", lag.grp.coef[5], "; n = ",n1,
                  "\nGroup2: intercept = ",lag.grp.coef[2], "; slope = ", lag.grp.coef[4], "; jp = ", lag.grp.coef[6], "; n = ",n2, " ")

# Plot the data with the fitted values
p1 <- filter(dat, pattern == "deficit") %>%
  ggplot(aes(x = x, y = y, color = group)) +
  geom_point() +
  geom_line(data = newdata, aes(x =x , y = fit.def), linewidth = 1.5) +
  labs(title = "Simulated data: Deficit Model",
       caption = def.cap) +
  theme_clean()

p2 <- filter(dat, pattern == "lag") %>%
  ggplot(aes(x = x, y = y, color = group)) +
  geom_point() +
  geom_line(data = newdata, aes(x =x , y = fit.lag), linewidth = 1.5) +
  labs(title = "Simulated data: Lag Model",
       caption = lag.cap) +
  theme_clean()

# Show the fitted values for each dataset
library(patchwork)
p1 + p2
```

| Plotting the Fitted Values Over the Original Data |
|---------------------------------------------------|
| <img width="938" height="526" alt="Screenshot 2025-10-03 at 4 21 17 PM" src="https://github.com/user-attachments/assets/537f6ab5-93fc-42c8-8a1b-8790324a09e4" /> |

# Part 4: `gnls()` Model Summary Without Suppressing the Y-Intercept

```
# Print the model summary
summary(gnls.def.m2)$tTable %>% round(3)
summary(gnls.lag.m2)$tTable %>% round(3)
```

| Hypothesis Testing Between Groups (No Plateau) |
|------------------------------------------------|
| <img width="415" height="309" alt="Screenshot 2025-10-03 at 4 59 26 PM" src="https://github.com/user-attachments/assets/adc0f917-7b6e-4101-8ff7-0bb589dd6a10" /> |

 
# Part 5: Calculating and Testing Level of Plateau Using `deltamethod()`

```
# Create a function to calculate the quad term and plateu level
quad_plat_fun2 <- function(mod) {
  # Extract the coefficients from the model
  a1 <- coef(mod)[[1]]
  b1 <- coef(mod)[[3]]
  jp1 <- coef(mod)[[5]]
  a2 <- coef(mod)[[2]]
  b2 <- coef(mod)[[4]]
  jp2 <- coef(mod)[[6]]
  
  # Calculate the quadratic term
  quad_term1 <- -0.5 * b1 / jp1
  quad_term2 <- -0.5 * b2 / jp2
  
  # Calculate the plateu value
  plateau_val1 <- a1 + b1 * jp1 + quad_term1 * jp1^2 
  plateau_val2 <- a2 + b2 * jp2 + quad_term2 * jp2^2
  
  # Calculate plateau difference
  plateau_diff <- plateau_val2 - plateau_val1
  
  # Return a list of both values
  return(list(quad_term = c(quad_term1, quad_term2), 
              plateau_val = c(plateau_val1, plateau_val2),
              plateau_diff = plateau_diff))
}

# Create a custom function that calculates standard error and does hypothesis testing on plateu
library(msm)
plateau_diff_h_test <- function(mod){
  # Calculate the plateaus for each group and their difference
  plat1 <- quad_plat_fun2(mod)$plateau_val[1]
  plat2 <- quad_plat_fun2(mod)$plateau_val[2]
  plat_diff <- quad_plat_fun2(mod)$plateau_diff
  
  # Calculate the standard error for plateau differences
  se <- deltamethod(g = ~ (x1 + x3 * x5 + (-0.5 * x3/x5) * x5^2) - (x2 + x4 * x6 + (-0.5 * x4/x6) * x6^2), 
                    mean = coef(mod), cov = vcov(mod))
  
  # Calculate residual degrees of freedom
  df <- length(mod$fitted) - nrow(mod$varBeta)
  
  # Run a t-test
  t_stat <- plat_diff/se
  p_val <- 2 * pt(abs(t_stat), df = df, lower.tail = FALSE)
  
  # Return the plateau differece, standard error, t-statistics, and p-value
  return(t(list(plat1 = plat1, plat2 = plat2, plateau_diff = plat_diff, se = se, t_stat = t_stat, df = df, p_val = p_val)))
}

# Do the plateau hypothesis testing on both models
plateau_diff_h_test(gnls.def.m1); plateau_diff_h_test(gnls.lag.m1)
```

| Plateau Differences and Testing Results |
|-----------------------------------------|
| <img width="558" height="79" alt="Screenshot 2025-10-03 at 5 14 06 PM" src="https://github.com/user-attachments/assets/afdda41e-6dea-4963-b12f-3c6c217408b9" /> |


# Part 6: Hypothesis Testing All Estimates Using Stratified Bootstrapping

```
# Load in packages
library(boot)

# Create a custom function with nls() in it; Supress the intercept and take the difference within it
est_nls <- function(data, mod, indices){
  # Sample the data
  d <- data[indices, ] # allows boot to select sample
  
  # Fit the model on the data, catching errors
  fit <- try(update(mod, data = d, control = gnlsControl(maxIter = 200)), # Increase iteration number
             silent = TRUE)
  
  # If model fails to converge, return NAs
  if (inherits(fit, "try-error")) {
    return(rep(NA_real_, 8))
  }
  
  # Extract coefficients
  a1 <- coef(fit)[1]; a2 <- coef(fit)[2]
  b1 <- coef(fit)[3]; b2 <- coef(fit)[4]
  jp1 <- coef(fit)[5]; jp2 <- coef(fit)[6]
  
  # Calculate some effects
  a2.effect <- a2 - a1
  b2.effect <- b2 - b1
  jp2.effect <- jp2 - jp1
  
  # Use custom function to calculate the plateau difference from the model
  pla1 <- quad_plat_fun2(fit)$plateau_val[1]
  pla2.effect <- quad_plat_fun2(fit)$plateau_diff
  
  # Return the coefficients
  return(c(a1 = a1, a2.effect = a2.effect, b2 = b2, b2.effect = b2.effect,
          jp1 = jp1, jp2.effect = jp2.effect,
          pla1 = pla1, pla2.effect = pla2.effect))
}

# Bootstrapping with 1000 replications for both datasets
iterations = 1000
def.results <- boot(data=def, statistic = est_nls, mod = gnls.def.m1, # Deficit model and deficit data
                    R = iterations, strata = def$group)

lag.results <- boot(data=lag, statistic = est_nls, mod = gnls.lag.m1, # Lag model and lag data
                    R = iterations, strata = lag$group)

# Create a custom function to report the boot results
boot_results <- function(boot_obj) {
  # Extract the mean of all the estimates
  estimate.means <- boot_obj$t0
  
  # Rename the estimates to something prettier
  names(estimate.means) <- c("a1", "a2.effect", "b1", "b2.effect", "jp1", "jp2.effect", "plat1", "plat2.effect")
  
  # Create an empty matrix and vector
  mat <- matrix(0, nrow = length(estimate.means), ncol = 3)
  vec <- rep(0, length(estimate.means))

  # Run a for loop to extract 95% CI from each estimate  
  for (ii in 1:length(estimate.means)) {
    # Get the 95% CI information
    CI.info <- boot.ci(boot_obj, type="bca", index=ii)
    # Get the upper and lower limits of the 95% CI
    LCL <- CI.info$bca[4]
    UCL <- CI.info$bca[5]
    # Create a variable for significance
    Significant <- ifelse(sum(LCL <= 0 & UCL >= 0) == 0, "Yes", "No") 
    # Use the CI to calculate the standard error
    se <- unname(abs(abs(UCL) - abs(estimate.means[ii]))/1.96)
    # Save information within the matrix
    mat[ii, ] <- c(se, LCL, UCL)
    vec[ii] <- Significant
  }

  # Create a dataframe to return
  dat <- data.frame(estimates = estimate.means,
                    se = mat[,1],
                    LCL = mat[,2],
                    UCL = mat[,3])
  dat <- round(dat, 3)
  dat$Sig <- vec

  # Return the dataframe with all useful information
  return(dat)
}

# Get the results from the bootstrap 
def.boot.results <- boot_results(def.results)
lag.boot.results <- boot_results(lag.results)

# Print out a table with both results
cbind(def.boot.results, lag.boot.results)
```

| Bootstrapping Results |
|-----------------------|
| <img width="679" height="173" alt="Screenshot 2025-10-03 at 5 10 38 PM" src="https://github.com/user-attachments/assets/bbdf9e69-df8e-4e61-b75c-4c81057ba8c3" /> |