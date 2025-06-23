# Overview
This wikipage will be introducing the topic of path analysis through lavaan. We will cover this topic in a lot of detail, beginning with simple regression, moving to multiple regression, and then using path analysis to create more complex models including mediation.

# Part 1: Simple Regression
This next section is to illustrate that path analysis is basically an extension of regression- we can obtain the same estimates and most of the information that we generally could by just using lm(). First we will start by explaining the dataset, which we will use for this example and more up ahead. The dataset is three **continuous variables** (x, y, z). They have been programed through the `mvrnorm()` function from the MASS package to have a set correlation with each other. To make these estimates true to what we programmed, a sample size of 5000 was chosen. Sample sizes less than 1000 risk deviating slightly from what we intended. Here is the code to generate the data.

#### Generating the data 
```
# Load in packages
library(tidyverse)
library(MASS)
library(lavaan)
library(semPlot)
library(semptools)

# Set seed
set.seed(123) 

# Set population parameters
mu <- c(50, 5, 100)  # Realistic means for x, y, z
Sigma <- matrix(c(9,    3.6, 2.4,
                  3.6, 2.25, 0.75,
                  2.4,  0.75,  4   ), nrow = 3)

# Set sample size
n <- 5000
  
# Generate observations
data <- as.data.frame(mvrnorm(n, mu = mu, Sigma = Sigma))

# Name the columns
colnames(data) <- c("x", "y", "z")
```

#### Running Simple Regression Through Lavaan
Here we specify three models and run three models. Using Lavaan syntax, we write out the models in a character string and then run them through the sem() function. We can then obtain the summaries of these models to see what the estimated parameters are + other information about model fit. Since these models are just identified- there is no reason to investigate model fit indices. 

```
# Specify the models
mod1_1 <- '
  y ~ x
'
mod1_2 <- '
  y ~ z
'
mod1_3 <- '
  z ~ x
'

# Run the models
fit1_1 <- sem(mod1_1, data)
fit1_2 <- sem(mod1_2, data)
fit1_3 <- sem(mod1_3, data)
```
#### Visualizing the Relationships
We can easily visualize relationships by generating path diagrams. However, this does require a lot of code to make the final produce look visually pleasing. That is what this next section of code is presenting. 

```
# View the standardized solutions on a path diagram
sr_list <- list(fit1.1 = fit1_1, fit1.2 = fit1_2, fit1.3 = fit1_3)

# Visualize the path diagrams
m_1 <- matrix(c(NA, NA, NA,
                "x", NA, "y",
                NA, NA, NA), byrow = TRUE, 3, 3)
m_2 <- matrix(c(NA, NA, NA,
                "z", NA, "y",
                NA, NA, NA), byrow = TRUE, 3, 3)
m_3 <- matrix(c(NA, NA, NA,
                "x", NA, "z",
                NA, NA, NA), byrow = TRUE, 3, 3)

# Save the matrices into a list
m_list <- list(m_1, m_2, m_3)

# Print out the path diagrams (standardized)
for(ii in 1:length(sr_list)) {
  # Set plot margins explicitly
  par(mar = c(10, 5, 6, 5)) # Increased bottom margin for title space (D L U R)
  
  plot <- semPaths(sr_list[[ii]], 
           whatLabels = "std", # standardized + pretty
           edge.label.cex = 1.6, # Makes loadings and errors larger
           layout = m_list[[ii]], # Uses specified matrix layout
           sizeMan = 10, # Size of boxed
           border.width = 3, # Thickness of box borders
           label.cex = 2, # Size of letters inside boxes
           edge.color = "black", # Makes all lines black
           edge.width = 3, # Make the lines thicker
           curve = 2, # Add curvature to double-headed arrows
           mar = c(10, 6, 6, 7.5) # Ensure semPaths respects margins (D L U R)
  )
  # Add Asterisks
  plot2 <- mark_sig(plot, sr_list[[ii]])
  plot(plot2)
}
```

First lets review the descriptives of our data. We see that there are three variables (x, y, z) and that they both have different means and standard deviations. In a covariance matrix, we can see that the variables with the larger standard deviation produces the larger variances (values on the diagonal) and we can see how variables covary with each other. Nothing is zero so they are related with each other to some extent. In the correlation matrix we can visualize exactly the strength of the correlations among variables. We see that the highest correlation is between z & y and that the weakest correlation is between x & y. 


| Descriptives | Covariance Matrix | Correlation Matrix |
|--------------|-------------------|--------------------|
| <img width="323" alt="Screenshot 2025-06-22 at 11 29 26 PM" src="https://github.com/user-attachments/assets/5d9e1d4c-883e-4356-a382-7f484715c2dd" /> | <img width="323" alt="Screenshot 2025-06-22 at 11 29 47 PM" src="https://github.com/user-attachments/assets/c8e1d19c-ffe1-4337-82f7-2b39edb7bb71" /> | <img width="323" alt="Screenshot 2025-06-22 at 11 30 03 PM" src="https://github.com/user-attachments/assets/40515076-07a2-4fee-9e12-aaf64bb6a845" />|

The in a simple regression, the **unstandardized beta coefficients** represent **covariance** between the two variables divided by the variance of the predictor. For example, in model 1 the covariance between x and y is 3.56 and the variance of x is 8.93 therefore 3.56/8.93 = 0.40. The residual variance for the same example is 0.81, which is considerably smaller than its original variance of 2.23. Therefore, if we divide the remaining residual variance 0.81 by the original variance 2.23 we would would get 0.81/2.23 = 36%, which subtracted from 1 will produce $`R^2`$. 

| Model 1 (Unstandardized) | Model 2 (Unstandardized) | Model 3 (Unstandardized) |
|--------------------------|--------------------------|--------------------------|
| <img width="470" alt="Screenshot 2025-06-22 at 11 27 15 PM" src="https://github.com/user-attachments/assets/3081cd91-e36c-400d-a898-d30a1def9d93" /> | <img width="470" alt="Screenshot 2025-06-22 at 11 27 31 PM" src="https://github.com/user-attachments/assets/2c3a32ec-6c6b-4c17-94e3-0ca88b0146a8" /> |  <img width="470" alt="Screenshot 2025-06-22 at 11 27 47 PM" src="https://github.com/user-attachments/assets/205f2204-1a94-47d4-889b-6a4a8933a45f" /> |

When examining **standardized beta coefficients**, we see that they are literally the **correlations**! I mean this literally makes sense but pretty cool to visually see. This is because we are viewing unadjusted slopes- these are expected to change when running multiple regression, since then the estimates of predictors will control for each others effects on the outcome. 

| Model 1 (Standardized) | Model 2 (Standardized) | Model 3 (Standardized) |
|------------------------|------------------------|------------------------|
| <img width="470" alt="Screenshot 2025-06-22 at 11 28 23 PM" src="https://github.com/user-attachments/assets/bcb0dc3c-1303-46a3-a282-73453866f004" /> |  <img width="470" alt="Screenshot 2025-06-22 at 11 28 35 PM" src="https://github.com/user-attachments/assets/f18019fd-c06b-4d89-8a8c-ef08480f23e3" /> |  <img width="470" alt="Screenshot 2025-06-22 at 11 28 48 PM" src="https://github.com/user-attachments/assets/ceb3cc9e-7b5f-433e-8812-278f78cfd933" /> |



# Part 2: Multiple Regression
In our previous 




# Part 1: Mediation Analysis
A mediation analysis is a statistical technique that tests whether the direct effect of predictor 'x' on outcome 'y' can be partially explained through mediator variable 'm'. The idea is that if mediation is taking place, then a significant effect from the product of the unadjusted effect of 'x' on 'm' (path a) and the adjusted effect of 'm' on 'y' (path b) should be present. Additionally we can calculate a mediation proportion by dividing that product by the unadjusted effect of 'x' on 'y' (path c), which can be derived by adding it's adjust effect counterpart (direct effect aka c') to the product of path a and path b. 

In terms of regression, we can write it out like this
```math
M = a *X + \epsilon
```
```math
Y = b *M + \ c'*X + \epsilon
```
```math
Y = c * X + \epsilon
```

### Generating the data

```
# load in packages
library(tidyverse)
library(ggplot2)
library(mediation)
library(lavaan)
library(semPlot)
library(semptools)

# Generate dummy data
set.seed(123) # For reproducibility
n <- 200 # Sample size

# Simulate dat
x <- rnorm(n, mean = 10, sd = 2) # Study hours
m <- 0.6 * x + rnorm(n, mean = 0, sd = 1.5) # Knowledge, influenced by X
y <- 0.4 * m + 0.3 * x + rnorm(n, mean = 0, sd = 1.2) # Exam score, influenced by M and X

# Combine into a dat frame
dat <- data.frame(x, m, y)
```

| Descriptives |
|--------------|
| <img width="417" alt="Screenshot 2025-06-18 at 5 17 22 PM" src="https://github.com/user-attachments/assets/4321d7cf-7fcd-4a7b-ba5e-01060d7a94e7" /> |

### Approach 1: Running 3 regressions 
Well technically regression model 2 and 3 is sufficient
```
# Run a mediation analysis using 3 regressions
mod1 <- lm(y ~ x, dat)
mod2 <- lm(m ~ x, dat)
mod3 <- lm(y ~ x + m, dat)

# Retrieve the slopes of interest
(c <- round(coef(mod1),3)["x"])
(a <- round(coef(mod2),3)["x"])
(b <- round(coef(mod3),3)["m"])
(`c'` <- round(coef(mod3),3)["x"])
(indirect_effect <- round(a * b,2))
(total_effect <- round(a * b + `c'`,3))
```
### Approach 2: Running a mediation analysis through `mediate()`
Requires mod2 and mod3 from above to work. The pro here is that it uses boot strapping- the con is that it is difficult to interpret the labels because they are weird. The `mediate()` function becomes available through the 'mediation' package. Additionally you need to specify which variable is the predictor of interest (treatment) and which one is the mediator. 
```
# Run a mediation analysis using mediation() function
med_mod <- mediate(mod2, mod3, treat = "x", mediator = "m", boot = TRUE, sims = 1000)
summary(med_mod)
```
### Approach 3: Running a mediation analysis through lavaan
This code is not intuitive but it is very neat! So here we are specifying the same two regressions that are required for Approach 1 and Approach 2. These models are specified under the '# Direct effects' line. Thus, this will tell lavaan to generate the estimates or the slopes as a typical regression and multiple regression would. Next, the `:=` notation is used to tell lavaan to calculate something after the regressions are completed. In this case, we are telling it to calculate the indirect effect, which is the produce of path a and path b (we labeled the estimates in the '# Direct effects' portion). Then, we used `:=` again to calculate the total effect, which is the indirect effect plus the direct effect of the main predictor (path c') on the outcome. Lastly, we can calculate the proportion of the mediation effect by using `:=` to divide the indirect effect (path a * path b) by the total effect (path c)
```
med_lav <- '
 # Direct effects
 m ~ a*x # path a
 y ~ b*m + c*x # path b and c
 
 # Indirect effects
 ind := a*b
 
 # Total effect
 total := c + (a*b)
 
 # Mediation Proportion
 Prop.med := ind/total
'

# Fit the model
fit <- sem(med_lav, data = dat)

# Summary of results
summary(fit, fit.measures = TRUE, standardized = TRUE, rsquare = TRUE)
parameterEstimates(fit)
```

### Mediation Output from all Approaches
We see below that all approaches led to the same estimates- however, some approaches show more information than others. For example, the main limitation for the three (or really two) regression approach is that the indirect effect of 0.208 does not have a p-value associated with it, thus we cannot know whether it is significant or not. This is not an issue for the `mediation()` and lavaan approach. When it comes to using `mediation()`, the output only shows you the indirect effect (ACME), the direct effect (ADE), the full effect (Total Effect) and the mediation proportion (Prop, Mediated)- ignoring the annoying labels chosen for this, it does not show use path a nor path b separately, just their product. With lavaan, we basically get all the information we want, it is nicely labeled, all estimated parameters have a p-value associated with it, and we can also calculate the proportion of variance explained by the model, which is a nice bonus. Thus, the lavaan approach while a bit awkward to specify produces the best model outputs. 

| Separate Regressions | `mediation()` | lavaan |
|----------------------|---------------|--------|
| <img width="414" alt="Screenshot 2025-06-18 at 5 39 48 PM" src="https://github.com/user-attachments/assets/a2994064-f4c6-4891-8a1e-6fb7d08acb26" /> | <img width="508" alt="Screenshot 2025-06-18 at 5 40 29 PM" src="https://github.com/user-attachments/assets/04b57ffc-a860-49ea-b93d-fe930cd7f647" /> | <img width="585" alt="Screenshot 2025-06-18 at 5 44 47 PM" src="https://github.com/user-attachments/assets/309b9fb6-24e4-494b-aef5-78d8f6c8fa80" />|

#### Visualizing the mediation
Additionally by using lavaan functions, we can take the models produced by `sem()` as an example and run them through `semPaths()` from the 'semPlot' package and `mark_sig()` from the 'semptools' package to create nice visuals! Below we showcase the mediation analysis  
```
# Plot our the path diagram 
m <- matrix(c(NA, "m", NA,
              NA, NA, NA,
              "x", NA, "y"), byrow = TRUE, 3, 3)

med_plot <- semPaths(fit, 
                     whatLabels = "est", # standardized + pretty
                     edge.label.cex = 1.75, # Makes loadings and errors larger
                     layout = m, # Uses specified matrix layout
                     sizeMan = 10, # Size of boxed
                     border.width = 3, # Thickness of box borders
                     label.cex = 1.4, # Size of letters inside boxes
                     edge.color = "black", # Makes all lines black
                     edge.width = 3, # Make the lines thicker
                     mar = c(5,5,6,5)) # D L U R

# Add asterisks to significant estimates
med_plot2 <- mark_sig(med_plot, fit)
plot(med_plot2)
```
| Visualizing Mediation Analysis |
|--------------------------------|
| <img width="455" alt="Screenshot 2025-06-18 at 6 03 34 PM" src="https://github.com/user-attachments/assets/701a8dda-35ea-448e-a734-9010f2bd9401" /> |


