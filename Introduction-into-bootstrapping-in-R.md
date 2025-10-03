# Overview
This wikipage will be covering bootstrapping in R. This is a relatively easy concept to understand, it is basically the process of resampling your data to produce estimates, standard errors, and 95% confidence intervals. This can be applies to single variables (a vector), a mean difference (vector), or model estimates from a resampled dataset. There are many guides to doing bootstrapping in R, here we will going over some of the ones that seemed the best. It is important to note while bootstrapping is pretty straight forward, there are A BUNCH of functions available online that basically all do the same thing! The guides that we will be using are the following:

1. [Bootstrapping Essentials: An Introduction and R Implementation](https://medium.com/@akif.iips/bootstrapping-essentials-an-introduction-and-r-implementation-9c739e60c42b)
2. [Bootstrapping in R](https://www.datacamp.com/doc/r/bootstrapping)
3. [Lesson 9 The bootstrap](https://bookdown.org/jgscott/DSGI/the-bootstrap.html)
4. [Bootstrap resampling and tidy regression models](https://www.tidymodels.org/learn/statistics/bootstrap/)

The first example will be covering doing bootstrapping with custom functions and for loops. Additionally it will introduce the `boot()` function, which is really good, that we will further expand upon on the second guide. The third guide is a bit redundant but it does show you how we can do bootstrapping with other functions that are pretty solid- it also explains bootstrapping in a lot of detail so it is a very good read. Due to the redundancy tho we will skip over the functions and code used in the guide. The fourth guide will teach us how to do bootstrapping but keeping everything nice and tidy- basically having lists of information saved within datasets for easy extraction- it also uses a nonlinear model as an example which is nice!

The first two guides alone should be sufficient for most bootstrapping related tasks and the third guide should be used to learn bootstrapping conceptually (reading it is more important than the code). Guide 4 is really good if you are working with nonlinear models!

# Part 1: Bootstrapping Essentials: An Introduction and R Implementation
- In this guide we will be learning how to create functions to do bootstrapping. First let's discuss exactly what we are doing and why. Essentially, we need to think of our sample now as a population, and from this population we can basically take samples (like a thousand) and use that to build a distribution of something. This something can be a distribution of means, a distributions of mean differences, or estimates from a model. The idea is that we are essentially creating an estimate and its distribution, which we can use to generate the standard error and 95% confidence interval for that estimate. This is what makes bootstrapping very powerful.
- So with that in mind, we have **four examples** to cover. 
- In the **first example** we create a custom function (that employs a for loop) to create a distribution of means from a single variable (vector). It works because we are using the `sample()` function within it, which picks values from the vector at random and does so **with replacement**, and creates a new vector (**bootstrap sample**) with the same size as the original vector. Then it takes the mean of the bootstrap sample, saves it, and repeats the process 1000 times. The output is then a vector of means calculated from 1000 resampled datasets, which we can take the mean of to get an overall mean and use the `quantile()` function to generate 95% confidence intervals. 
- In the **second example** we are creating a custom function (that has a for loop within it) that resamples a **whole dataset** (so now the created dataset of the same size as the original is the bootstrap sample), runs a simple linear regression on it, and returns both the y-intercept and slope coefficient. So basically the output of this process is a dataset where the first variable contains the y-intercepts of the same model fitted on resampled data and the second variable is the slopes. We can then use the `apply()` function to get the means of the estimates and then the `quantile()` function to get their 95% confidence intervals. 
- The **third example** gets the most interesting since now we want to calculate the mean difference from **two groups**. This is done using a for loop! We create new datasets essentially, one for each group (this is important since here we make sure the **sample sizes for each group remain the same!**), resample them, and then take their mean difference. The vector of mean differences, we can take the mean of it and calculate its 95% CI. This is also a way to do hypothesis testing!
- The **fourth example** is the approach that is **most ideal to use**. Here we get introduced to the `boot()` function from the 'boot' package. This function is powerful because it does bootstrapping quicker and it gives us a plethora of information about the variables or estimates we want to calculate from resampled data. This function works only works by first specifying a custom function that **must include** the argument 'indices' in it. This argument is used by `boot()` to resample the data for you. Whatever is specified within the `return()` function inside the custom function is what `boot()` will get 95% CI's for- this is good because `return()` accepts vectors, so we can create a vector filled with different estimates and `boot()` will take care of the rest. To get the 95% specifically, use the `boot.ci()` function on the output of `boot()`.

#### Custom bootstrapping mean of a variable
```
# Set the seed
set.seed(555)

# Create a dataset
mydata <- c(12, 15, 13, 16, 18, 19, 11, 17, 14, 20, 28, 25, 32, 13, 9, 18, 24, 29, 21)

# Create a function for generating bootstrap samples (vector) and then taking its mean
boot <- function(data, n) {
  means <- rep(NA, n) # Create an empty vector
  
  for (i in 1:n){
    samples <- sample(data, size = length(data), replace = TRUE) # vector of randomly chosen values
    means[i] <- mean(samples) # get the means of chosen bootstrap sample
  }
  return(means)
}

# Run the function on the data
n <- 1000
boot_means <- boot(mydata, n) # vector of means
m <- mean(boot_means) # mean of means
se <- sd(boot_means)
m; se # Print the mean of means and the se

# Get the lower and upper confidence intervals
lcl = quantile(boot_means, 0.025)
ucl <- quantile(boot_means, 0.975)
c(lcl, ucl)

# Plot the means and the 95% confidnece intervals
plot(density(boot_means), main = "Density PLot")
abline(v = m , col = "red" , lwd = 2 , lty = 1)
abline(v = c(lcl, ucl), col = "red", lwd = 1.5, lty = 2)
```

| Density Plot of the Bootstrapped Means of A Vector |
|----------------------------------------------------|
| <img width="611" height="414" alt="Screenshot 2025-10-02 at 8 27 11 PM" src="https://github.com/user-attachments/assets/a058b592-68e5-40cb-bb02-d04b29305504" /> |

#### Custom bootstrapping two estimates of a `lm()` model
```
# Set seed
set.seed(123)

# load MASS package for birthwt data
library(MASS)
data("birthwt")

# Set boostrap sample number
n <- 1000

# Create a bootstrap function for regression coefficients
func1 = function(data , n) {
  b = matrix(NA, nrow = n, ncol = 2)
  
  for (i in 1:n) {
    # Sample data with replacement
    samples = data[sample(1:nrow(data), size = nrow(data), replace = T), ]
    #run regression of sampled data
    boot_model = lm(bwt ~ smoke, data = samples)
    #store coefficient
    b[i, ] = coef(boot_model)
  }
  
  return(b)
}

# call the function to boostrap the data and report the coeffiecients
bootstrap_b <- func1(birthwt, n)

# Get the mean for both coefficients
mean_boot_b <- apply(bootstrap_b, 2, mean)
mean_boot_b

# Calculate the 95% CI for both coefficients
ci_intercept <- quantile(bootstrap_b[, 1], c(0.025, 0.975)) # Intercept
ci_slope <- quantile(bootstrap_b[, 2], c(0.025, 0.975)) # Coefficient
ci_intercept; ci_slope

# Plot the bootstrap results for the intercepts
plot(density(bootstrap_b[, 1]), main = "density plot of the estimated intercept")
abline(v = c(ci_intercept, mean_boot_b), col = "red", lwd = 1, lty = 2)

# Plot the bootstrap results for the slopes
plot(density(bootstrap_b[, 2]), main = "density plot of the estimated slope")
abline(v = c(ci_slope, mean_boot_b), col = "red", lwd = 1, lty = 2)
```

| Bootstrap Intercept Plot | Bootstrap Slope Plot |
|--------------------------|----------------------|
| <img width="611" height="414" alt="Screenshot 2025-10-02 at 8 34 08 PM" src="https://github.com/user-attachments/assets/c4ca31ef-72f4-43be-9334-2066808591c0" /> | <img width="611" height="414" alt="Screenshot 2025-10-02 at 8 34 21 PM" src="https://github.com/user-attachments/assets/79d349df-3b93-4331-9013-fe208910997e" /> |

#### Custom bootstrapping mean difference between two groups (hypothesis testing)
```
# Set seed
set.seed(123)

# Let's create two groups that will represent effect of treatment on cancer mortality
n = 50
drug_A <- rbinom(n, 1, 0.4)
drug_B <- rbinom(n, 1, 0.5)

mydata <- data.frame(
  group <- rep(c("A", "B"), each = n),
  outcome <- c(drug_A, drug_B)
)

rate_A <- mean(mydata$outcome[mydata$group == "A"])
rate_B <- mean(mydata$outcome[mydata$group == "B"])

# Get the mean difference
diff <- rate_B - rate_A
diff # Mortality is 16% lower in drug A compared to drug b

# Let's generate a 95% CI for this difference using bootstrapping
B <- 5000
boot_diff <- numeric(B) # empty vector

# Create a for loop instead of a function 
for (i in 1:B) {
  boot_A = sample(mydata$outcome[mydata$group == "A"], size = n, replace = T)
  boot_B = sample(mydata$outcome[mydata$group == "B"], size = n, replace = T)
  
  boot_rate_A = mean(boot_A)
  boot_rate_B = mean(boot_B)
  
  boot_diff[i] = boot_rate_B - boot_rate_A
}

# Get the mean of the mean difference
boot_mean_diff <- mean(boot_diff)
boot_mean_diff

# Get the 95% CI for the mean difference
ci_lower <- quantile(boot_diff, 0.025)
ci_upper <- quantile(boot_diff, 0.975)
ci_lower; ci_upper

# Plotting the results
boot_data = data.frame(boot_diff = boot_diff)

library(ggplot2)
ggplot(boot_data, aes(x = boot_diff)) +
  geom_density(fill = "cyan", alpha = 0.5)+
  geom_vline(xintercept = boot_mean_diff, color = "red", lwd = 1, show.legend = T, aes(label = "Mean"))+
  geom_vline(xintercept = ci_lower, color = "blue", lwd = 1, lty = 2, show.legend = T, aes(label = "95% CI Lower"))+
  geom_vline(xintercept = ci_upper, color = "blue", lwd = 1, lty = 2, show.legend = T, aes(label = "95% CI Upper"))+
  labs(title = "Density Plot of Bootstrapped Mortality Rate Difference",
       x = "Difference in mortality rate (drug B - drug A)",
       y = "Density")+
  theme_bw()
```

| Plotting the Mean Difference From Data Boostrapping |
|-----------------------------------------------------|
| <img width="611" height="436" alt="Screenshot 2025-10-02 at 8 36 04 PM" src="https://github.com/user-attachments/assets/c412f004-8d59-4f1a-93de-3931a4980af1" /> |

#### Using `boot()` to get the 95% CI of the mean of a vector 
```
# Load necessary library
library(boot)

# Simulate some data
set.seed(555)
data <- rnorm(100, mean = 25, sd = 7)

# Define the function for bootstrapping (mean)
boot_mean <- function(data, indices) {
  sample_data <- data[indices]  # Resample with replacement
  return(mean(sample_data))
}

# Run bootstrap
results <- boot(data = data, statistic = boot_mean, R = 1000)

# Print results
print(results)
boot.ci(results, type = "perc")  # 95% CI using percentile method
```
| `boot()` and `boot.ci` output |
|-------------------------------|
| <img width="438" height="387" alt="Screenshot 2025-10-02 at 8 42 57 PM" src="https://github.com/user-attachments/assets/31a5a7a1-06ee-4060-8760-d137600bdc3d" /> |


# Part 2: Bootstrapping in R
- This section is where we get more into the meat of using the `boot()` function. As mentioned, this function is very powerful and very versatile, however it requires the user to first create a custom function that instructs `boot()` on what to do. There are basically three components to the function to get `boot()` to work. First it needs to an argument for the data, whether it is a vector or a data frame, next it needs to have 'indices' as one of the arguments (this is what `boot()` uses to resample the data), and lastly the estimate that we want boot to produce for each iteration needs to be specified within the `return()` function inside the custom function. Additionally, we will add a 'formula' argument into our custom function to make it more versatile. 
- For our **first example** we are creating a custom function that will be used to run a multiple regression on resampled data and return the R^2 for each once. 
- The **second example** runs the same multiple regression on the resampled dataset but this time returns a vector that contains all estimates from the model (y-intercept, slope1, slope2). 
- Like before, we can get the 95% confidence intervals from the `boot()` output by using the `boot.ci()` function. What is also nice is that we can use `plot()` on the boot object to get a histogram and a qqplot of wha we bootstrapped. 
- We also have a **bonus example** that we created with the help of Grok. This one is very important because we show how to use `boot()` to resample data that has a factor of interest within it (grouping structure). We want the resampling to have the same number of observations for each level of the factor, and specifying the group name into the 'strata' argument within `boot()` is how we do this! Additionally we bring back all of the estimated coefficients from the model. Also notice this is the same example used from the first guide to calculate mean differences!

#### Using `boot()` to get the R^2 from the same multiple regression on resampled data
```
# Load in the package
library(boot)

# Create a function that returns the R squared from a lm() model of the data
rsq <- function(formula, data, indices) {
  d <- data[indices,] # allows boot to select sample
  fit <- lm(formula, data=d)
  return(summary(fit)$r.square)
}

# Bootstrapping with 1000 replications
results <- boot(data = mtcars, statistic = rsq, R = 1000, formula = mpg~wt+disp)

# View results
results
boot.ci(results, type = "bca")
plot(results) # Can instantly plot this information!
```

| plot() on boot object (R^2) |
|-----------------------------|
| <img width="627" height="417" alt="Screenshot 2025-10-02 at 9 01 59 PM" src="https://github.com/user-attachments/assets/07671dc3-1fa7-4cb6-b1f1-f3bf96f0516d" /> |

#### Using `boot()` to get all parameter estimates from a the same multiple regression on resampled data
```
# Create a function to return all of the estimated parameters
bs <- function(formula, data, indices){
  d <- data[indices, ]
  fit <- lm(formula, data=d)
  return(coef(fit))
}

# Bootstrapping with 1000 replications
results <- boot(data=mtcars, statistic = bs, R=1000, formula=mpg~wt+disp)

# view results
results
plot(results, index=1) # intercept
plot(results, index=2) # wt
plot(results, index=3) # disp

# get 95% confidence intervals
boot.ci(results, type="bca", index=1) # intercept
boot.ci(results, type="bca", index=2) # wt
boot.ci(results, type="bca", index=3) # disp
```

| `boot()` Output | `boot.ci()` output (has to be done for each estimate individually) |
|-----------------|--------------------------------------------------------------------|
| <img width="494" height="253" alt="Screenshot 2025-10-02 at 9 05 32 PM" src="https://github.com/user-attachments/assets/00185806-5adc-4e9c-a459-3a68f7b99cb4" /> |  <img width="621" height="573" alt="Screenshot 2025-10-02 at 9 06 21 PM" src="https://github.com/user-attachments/assets/83c780a5-7564-4e66-b0bf-605cdb45a09c" /> |

#### Using `boot()` to get mean differences (using `lm()`) between two groups
```
library(boot)

# Create the dataset
n <- 50
set.seed(123)  # For reproducibility (add this!)
drug_A <- rbinom(n, 1, 0.4)
drug_B <- rbinom(n, 1, 0.5)

mydata <- data.frame(
  group = rep(c("A", "B"), each = n),
  outcome = c(drug_A, drug_B)
)

# Turn group into a factor
mydata$group <- factor(mydata$group)

# Create the function that will go within boot()
boot_fun <- function(data, indices) {
  # Resample the full data (stratified, so balanced groups)
  boot_data <- data[indices, ]
  
  # Run regression on resampled data
  mod <- lm(outcome ~ group, boot_data)
  
  # Return vector of two estimates: intercept and slope
  return(c(coef(mod)[1], coef(mod)[2]))
}

# Run bootstrap (R=1000, with strata for group-balanced resampling)
results <- boot(data = mydata, statistic = boot_fun, R = 1000, strata = mydata$group)

# Print results (shows t0 as original estimates, t as 1000 x 2 matrix)
print(results)

# Get 95% percentile CIs for each estimate
ci_intercept <- boot.ci(results, type = "perc", index = 1)  # For intercept (col 1)
ci_slope <- boot.ci(results, type = "perc", index = 2)      # For slope (col 2)

print(ci_intercept)
print(ci_slope)
```

| `boot()` Output | `boot.ci()` Output |
|-----------------|--------------------|
| <img width="487" height="237" alt="Screenshot 2025-10-02 at 9 12 52 PM" src="https://github.com/user-attachments/assets/db7b1adc-4891-4332-bd98-58b3aa5351ce" /> | <img width="490" height="384" alt="Screenshot 2025-10-02 at 9 13 27 PM" src="https://github.com/user-attachments/assets/87f0959d-fc01-4b33-a322-3d948e689733" /> |

# Part 3: Bootstrap resampling and tidy regression models
- As mentioned we skipped the 3rd guide because its information was redundant to what `boot()` can already do. However, for this guide we will be exploring functions form the 'tidymodels' package. This package is like 'tidyverse' where it contains several packages within it so in reality many of these functions come from packages that are apart of this ecosystem. 
- The first to discuss is the `bootstraps()` function. This function generates a dataset called a 'bootstraps' object, where each bootstrap sample is given an ID and a variable called 'splits' contains the full resampled dataset and can be accessed. Well technically, this list does contain the resampled data within it but you can only open it by using the `analysis()` function. 
- Next we create a custom function, which really is just the model that we want to use on the data and in this function we have the data argument (here we call it 'split') within the `analysis()` function so we can open it and then run the model. We are running a nonlinear model using the `nls()` function so we also need to specify starting values within it.
- Once the custom function is ready we using 'tidyverse' functions to create a new variable called model using the `mutate()` function. To make the custom function run on every single resampled dataset within the 'bootstraps' object, we used the `map()` function from the 'purrr' package which acts like a for loop or `sapply()`. We then use `map()` again to take the model output and convert that into a dataframe using the `tidy()` function.
- All of these new variables we are creating within the 'bootstraps' dataframe object are basically hidden as lists, this is done on purpose to keep everything tidy (datasets and other information corresponding to the same row as the resampled data it came from). However to view this information, we can use the `unnest()` function, which we will do on the 'coef_info' variable to view all of beta coefficients from the models plus other information like their standard errors, t statistics, and p values (in all honesty we really only care about the estimates). [We can skip this step entirely in our analysis since the `int_pctl()` function summarises this information for us]
-  Skipping the previous step, we can use the `int_pctl()` function on the nested model coefficients saved as a tibble and that will provide the mean estimate and the 95% confidence interval. It will do it for all estimates in the model. Basically after this step you are completely done.
- **Bonus:** The `bootstraps()` function also has a 'strata' argument which will make sure that resampling will include the same number of observations for the levels of a specified factor in the data.
- The next chunk of code is focused on **calculating fitted values** from the model. Since we are resampling the data and running the same model on it, we will have differences in the produced estimates (duh), which will have an effect on what the fitted or predicted values are (this makes sense). What we can do is use the `augment()` function on each of the models by using `map()`, which will produce a dataset of fitted values, one for each of observations in the resampled data. We can then take these fitted values and pass them into `ggplot()` to basically plot them. I was also thinking (yet I don't know if this is true), if this can potentially be another way to calculate standard errors at specific levels of the predictor 'x', in the same way we have done using the delta method! Additionally, we also learn that if we do **not know how to specify the nonlinear model**, which is reasonable considering that they are tricky, we can use the `smooth.spline()` function, which will basically fit the best nonlinear model for the data (specify degrees of freedom to 4 for nonlinear relationships). We can then use the `augment()` function again on this model to get the fitted values and plot them. So basically here we learn `smooth.spline()` is a shortcut! 

#### Using `bootstraps()` to Get Estimates and Their 95% CI From the same Nonlinear Model used on Resampled Data 
```
# Load in packages
library(tidymodels)
library(ggplot2)

# Set seed
set.seed(27)

# Plot the data
p <- ggplot(mtcars, aes(wt, mpg)) +
  geom_point() +
  theme_linedraw()
p

# Fit a nonlinear least squares model
nlsfit <- nls(mpg ~ k / wt + b, mtcars, start = list(k = 1, b = 0))
summary(nlsfit)

# Instert the fitted lines into ggplot graph (only works for simple regression)
p + geom_line(aes(y = predict(nlsfit)))

# Bootstrap the data 2000 times (save it as tidy)
boots <- bootstraps(mtcars, times = 2000, apparent = TRUE)
boots # a dataframe with lists within it, each one contains bootstrapped sample

# We can then run the same nonlinear regression on each data frame and save it within boots_model
fit_nls_on_bootstrap <- function(split) {
  nls(mpg ~ k / wt + b, analysis(split), start = list(k = 1, b = 0))
}

# Save the model output and the model output within a tibble in a new dataset
boots_models <- boots %>%
  mutate(model = map(splits, fit_nls_on_bootstrap),
         coef_info = map(model, tidy))

# In a new dataset, unnest the coef_info variable, so that we can fully see the output
boots_coefs <- boots_models %>% 
  unnest(coef_info)

# Calculating confidence intervals using the percentile method (cool shortcut)
percentile_intervals <- int_pctl(boots_models, coef_info)

# We can also plot the confidence intervals from the bootstrap
boots_coefs %>%
  ggplot(aes(x = estimate)) +
  geom_histogram() +
  facet_wrap(~term, scales = "free") +
  geom_vline(data = percentile_intervals, aes(xintercept = .lower), color = "blue") +
  geom_vline(data = percentile_intervals, aes(xintercept = .upper), color = "blue") +
  theme_classic()
```

| `int_pctl()` Output | Plotted Estimates and their 95% CI |
|---------------------|------------------------------------|
| <img width="406" height="115" alt="Screenshot 2025-10-02 at 9 49 22 PM" src="https://github.com/user-attachments/assets/fcb1bdc1-d113-409f-9882-9d23ea967df9" /> | <img width="582" height="428" alt="Screenshot 2025-10-02 at 9 49 40 PM" src="https://github.com/user-attachments/assets/94d6193a-45e3-489c-99d3-ea37b32a2e95" /> |


#### Getting fitted values for the nonlinear models using `augment()` and `ggplot()`
```

# Use augment() function to produce fitted values and errors for each observation in the data
boot_aug <- boots_models %>%
  sample_n(200) %>% # Picks 200 bootstraps at random
  mutate(augmented = map(model, augment)) %>%
  unnest(augmented)

# Use augmented dataset to plot the fitted values for each bootstrap sample
ggplot(boot_aug, aes(wt, mpg)) +
  geom_line(aes(y = .fitted, group = id), alpha = .2, col = "blue") +
  geom_point() +
  theme_linedraw()


# Plotting shortcut, using the `smooth.spline()` function with the `augment()` function
fit_spline_on_bootstrap <- function(split) {
  data <- analysis(split)
  smooth.spline(data$wt, data$mpg, df = 4)
}

# Createa a dataset that has the smooth.splines() output plus the augment() output for it
boot_splines <- boots %>%
  sample_n(200) %>%
  mutate(spline = map(splits, fit_spline_on_bootstrap),
         aug_train = map(spline, augment))

splines_aug <- boot_splines %>%
  unnest(aug_train)

# Plot the fitted values that came from the smooth.splines() + augment()
ggplot(splines_aug, aes(x,y)) +
  geom_line(aes(y = .fitted, group = id), alpha = 0.2, col = "blue") +
  geom_point() + 
  theme_linedraw()
```

| Fitted Values From the `nls()` and `smooth.spline()` models |
|-------------------------------------------------------------|
| <img width="582" height="428" alt="Screenshot 2025-10-02 at 10 03 54 PM" src="https://github.com/user-attachments/assets/169c7cb0-7c4c-48b1-8c21-7aa3d6fa52ed" /> |
