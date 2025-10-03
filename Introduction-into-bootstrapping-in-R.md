# Overview
This wikipage will be covering bootstrapping in R. This is a relatively easy concept to understand, it is basically the process of resampling your data to produce estimates, standard errors, and 95% confidence intervals. This can be applies to single variables (a vector), a mean difference (vector), or model estimates from a resampled dataset. There are many guides to doing bootstrapping in R, here we will going over some of the ones that seemed the best. It is important to note while bootstrapping is pretty straight forward, there are A BUNCH of functions available online that basically all do the same thing! The guides that we will be using are the following:

1. [Bootstrapping Essentials: An Introduction and R Implementation](https://medium.com/@akif.iips/bootstrapping-essentials-an-introduction-and-r-implementation-9c739e60c42b)
2. [Bootstrapping in R](https://www.datacamp.com/doc/r/bootstrapping)
3. [Lesson 9 The bootstrap](https://bookdown.org/jgscott/DSGI/the-bootstrap.html)
4. [Bootstrap resampling and tidy regression models](https://www.tidymodels.org/learn/statistics/bootstrap/)

The first example will be covering doing bootstrapping with custom functions and for loops. Additionally it will introduce the `boot()` function, which is really good, that we will further expand upon on the second guide. The third guide is a bit redundant but it does show you how we can do bootstrapping with other functions that are pretty solid- it also explains bootstrapping in a lot of detail so it is a very good read. The last guide will teach us how to do bootstrapping but keeping everything nice and tidy- basically having lists of information saved within datasets for easy extraction- it also uses a nonlinear model as an example which is nice!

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

# Plot the bootstrap results for the slope
plot(density(bootstrap_b[, 2]), main = "density plot of the estiamted coefficients")
abline(v = c(ci_slope, mean_boot_b), col = "red", lwd = 1, lty = 2)
```