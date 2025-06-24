# Overview
We will be going over an example that will somewhat resemble an analysis that will be done for ONR. The research question is how do different metrics of the Depression Anxiety Stress Scales (DASS) measure relate to performance on an inhibition task (that contains several trials). For the purposes of this example, we will keep the data simple by having **normally distributed proportions** that represent performance for the outcome. For binary outcomes, a bayesian model will need to be used, which is way too advanced to cover in this wiki page. Additionally we will also be investigating how model performance varies when:
1) predictors are highly correlated, and 
2) how models differ when additional covariates and interactions are added into the mix. 

Once a well understanding of these models is accomplished- they will be recreated in a different wiki page with Bayesian statistics. From there, we will also introduce a GLM component where the outcome will be modeled through the Bernoulli distribution. Also we will be using a sample size of 5000 just to reproduce the estimates that we were interested in simulating. 

# Step 1: Multiple Regression (No Multicollinearity)
Let's start by running a model on data that is essentially ideal. 
#### Generating the data
```
# Load required packages
library(tidyverse)
library(MASS)    
library(lavaan)  
library(semPlot) 
library(kableExtra)

# Set seed for reproducibility
set.seed(123)

# Set population parameters
b0 = .5
b1 = -.05
b2 = -.06
b3 = -.04
sig = .12 # more appropriate for logistic model

# Step 1: Generate synthetic data
n <- 5000  # Sample size

# Create a correlation matrix (moderate correlations)
cov_matrix <- matrix(c(
  1.0, 0.5, 0.4,
  0.5, 1.0, 0.55,
  0.4, 0.55, 1.0
), nrow = 3)

# Generate predictors from multivariate normal distribution
predictors <- mvrnorm(n, mu = c(0, 0, 0), Sigma = cov_matrix)

# Create data frame with new variable names
data <- data.frame(
  x1 = predictors[, 1],  # anxiety
  x2 = predictors[, 2],  # depression
  x3 = predictors[, 3]   # stress
)

# Generate a linear predictor with noise
data$y <- b0 + b1 * data$x1 + b2 * data$x2 + b3 * data$x3 + rnorm(n, mean =0, sd = sig)

# Force the outcome to be between 0 and 100
data$y <- pmax(0, pmin(1, data$y ))
```
#### Running the models through Lavaan
```
# Specify the models
mod <- '
  # Direct paths
  y ~ x1 + x2 + x3
'

# Fit the model
fit <- sem(mod, data)
```
#### Visualizing the output
```
# Visualize the standardized betas
m  <- matrix(c("x1", NA, NA,
               "x2", NA, "y",
               "x3", NA, NA), byrow = TRUE, 3, 3)

plot <- semPaths(fit, 
                 whatLabels = "std", # standardized + pretty
                 edge.label.cex = 1.4, # Makes loadings and errors larger
                 layout = m, # Uses specified matrix layout
                 sizeMan = 9, # Size of boxed
                 border.width = 3, # Thickness of box borders
                 label.cex = 1.4, # Size of letters inside boxes
                 edge.color = "black", # Makes all lines black
                 edge.width = 3, # Make the lines thicker
                 curve = 4, # Add curvature to double-headed arrows
                 mar = c(5, 12, 5, 8) # Ensure semPaths respects margins (D L U R)
)

# Show the covariances as curves
my_curve_list <- c("x3 ~~ x1" = -5,
                   "x2 ~~ x1" = -5,
                   "x2 ~~ x3" = -5)
plot <- set_curve(plot, my_curve_list)

# Add asterisks
plot_asterisks <- mark_sig(plot, fit)
plot(plot_asterisks)
```
Below we have some information about our model. Let's begin with the descriptives and the move to the model output. As mentioned we have 5000 observations and the mean scores for all three predictors are 0. For our outcome, we see that we were successful in simulating a variable that represents normally distributed proportions, since the mean is 0.5 and the range of values are fixed between 0 and 1. 

The correlations are great because they are very informative about our data. We see that our outcome is nicely related with all three of our predictors, and that their relationship is negative. This makes sense since we would expect individuals with higher anxiety, stress, and depression to perform poorer on our cognitive task. Additionally, we can see how correlated the predictors are with each other. Realistically, we expect our predictors to be correlated quite moderately with each other, since they are very similar yet not identical constructs. Therefore this is a good simulation for real world data (that is clean). 

| Descriptives | Covariance | Correlation |
|--------------|------------|-------------|
| ![Screenshot 2025-06-23 at 6 11 00 PM](https://github.com/user-attachments/assets/bb89a1ed-8fc8-4d57-a930-47a2a328d371) | ![Screenshot 2025-06-23 at 6 24 55 PM](https://github.com/user-attachments/assets/5ca9b704-7938-479a-97af-b749622da80e) |  ![Screenshot 2025-06-23 at 6 11 34 PM](https://github.com/user-attachments/assets/412dc1be-fa33-4dd3-ab84-7a9497ee1d68) |

First we start by visualizing the unstandardized model. This is telling us the relationship between the predictor and the outcome, after controlling for the effects of the other outcomes, in their original units. The numerator part of the slope (or betas) contains the units of the outcome- which in our case is a proportion. Thus, we can interpret these values as the expected change in proportion for every one unit increase in the level of the predictor. The residual variance of y indicates how much variance is left in the original units of y.

The second model arguably can be considered more important. First thing I wanted to point out that no matter standardized or unstandardized the model from the path diagram **always produces correlations not covariances of the predictors**. Next we see that each predictor is significant, each has a negative slope which makes sense with how the data were generated and together explain a little over half of the variance of the outcome. When comparing this back to the correlations of the outcome with the predictors, which represent the unadjusted slopes, we see that the largest correlation is r = -0.61, which corresponds to an $`R^2`$ of 1 - 0.61$`^2`$ = 62%. Thus, including all predictors in the model did result in a larger $`R^2`$ than using simple regressions- this is a good thing!

| Model Output (Unstandardized) | Model Output (Standardized) |
|-------------------------------|-----------------------------|
| ![Screenshot 2025-06-23 at 6 17 33 PM](https://github.com/user-attachments/assets/7ff8411c-314d-4edb-af47-fcd373ed59d6) | ![Screenshot 2025-06-23 at 6 16 16 PM](https://github.com/user-attachments/assets/519cc73f-20e1-43f5-b9a4-24713e493d0f) |

# Step 2: Multiple Regression (Multicollinearity)
For some reason, our actual data for ONR does contain predictors that happened to be highly correlated with each other. This is a bit unusual since the manual and other papers report correlations among the predictors more similarly to what we simulated in the previous section. Thus, the point of this section is to see how the model estimates get influenced from introducing multicollinearity.

#### Generating the data
```
# Load required packages
library(tidyverse)
library(MASS)    
library(lavaan)  
library(semPlot) 
library(kableExtra)

# Set seed for reproducibility
set.seed(123)

# Set population parameters
b0 = .5
b1 = -.05
b2 = -.06
b3 = -.04
sig = .12 # more appropriate for logistic model

# Step 1: Generate synthetic data
n <- 5000  # Sample size

# Create a correlation matrix (moderate correlations)
cov_matrix <- matrix(c(
  1.0, 0.75, 0.80,
  0.75, 1.0, 0.83,
  0.80, 0.83, 1.0
), nrow = 3)

# Generate predictors from multivariate normal distribution
predictors <- mvrnorm(n, mu = c(0, 0, 0), Sigma = cov_matrix)

# Create data frame with new variable names
data <- data.frame(
  x1 = predictors[, 1],  # anxiety
  x2 = predictors[, 2],  # depression
  x3 = predictors[, 3]   # stress
)

# Generate a linear predictor with noise
data$y <- b0 + b1 * data$x1 + b2 * data$x2 + b3 * data$x3 + rnorm(n, mean =0, sd = sig)

# Force the outcome to be between 0 and 100
data$y <- pmax(0, pmin(1, data$y ))

```

#### Running the models through Lavaan
```
# Specify the models
mod <- '
  # Direct paths
  y ~ x1 + x2 + x3
'

# Fit the model
fit <- sem(mod, data)
```
#### Visualizing the output
```
# Visualize the standardized betas
m  <- matrix(c("x1", NA, NA,
               "x2", NA, "y",
               "x3", NA, NA), byrow = TRUE, 3, 3)

plot <- semPaths(fit, 
                 whatLabels = "std", # standardized + pretty
                 edge.label.cex = 1.4, # Makes loadings and errors larger
                 layout = m, # Uses specified matrix layout
                 sizeMan = 9, # Size of boxed
                 border.width = 3, # Thickness of box borders
                 label.cex = 1.4, # Size of letters inside boxes
                 edge.color = "black", # Makes all lines black
                 edge.width = 3, # Make the lines thicker
                 curve = 4, # Add curvature to double-headed arrows
                 mar = c(5, 12, 5, 8) # Ensure semPaths respects margins (D L U R)
)

# Show the covariances as curves
my_curve_list <- c("x3 ~~ x1" = -5,
                   "x2 ~~ x1" = -5,
                   "x2 ~~ x3" = -5)
plot <- set_curve(plot, my_curve_list)

# Add asterisks
plot_asterisks <- mark_sig(plot, fit)
plot(plot_asterisks)
```
Descriptives wise they should be the same as our previous examples- no means, sample sizes, or standard deviations were changed by the code. Now for the correlation table there are definitely some differences. The most obvious as that the correlations among the predictors is not pretty high, which people would refer to as **multicollinearity** (r = 0.75 - 0.80). A consequence of this actually is that the correlations between each predictor and the outcome has increased! As a consequence, we now how a dataset where all variables are pretty highly correlated with each other and we can see how that will influence the output of the multiple regression.  

| Descriptives | Covariance | Correlation |
|--------------|------------|-------------|
| ![Screenshot 2025-06-23 at 6 44 13 PM](https://github.com/user-attachments/assets/7e4695d4-24e3-40ec-8394-aedf82378c57) | ![Screenshot 2025-06-23 at 6 44 33 PM](https://github.com/user-attachments/assets/45a7cff5-4164-4c1c-aed3-8f9b6a7f9ad1) | ![Screenshot 2025-06-23 at 6 44 43 PM](https://github.com/user-attachments/assets/76f9c1e2-331c-493d-b234-7a2ece7f46fb) |

Here we can see the unstandardized and standardized beta coefficients. We see that all of the predictors are still significant, meaning that they are statistically different than 0. We see that the residual variance of y for the standardized model is 43%. We can then compare this to the highest correlation between a predictor and the outcome, which is x2 and y with a correlation of -0.71. In terms of how much variance remained for that simple regression, it is 1 - $.71^2$ = 50%. Thus, here we have a model where including predictors with multicollinearity, lead to a better model than just using simple regression. However, we should acknowledge that including two predictors into the model just to explain 7% more variance is not ideal. 

| Model Output (Unstandardized) | Model Output (Standardized) |
|-------------------------------|-----------------------------|
| ![Screenshot 2025-06-23 at 6 57 12 PM](https://github.com/user-attachments/assets/a190df4d-6198-4477-821b-4f43617d50a7) | ![Screenshot 2025-06-23 at 6 56 37 PM](https://github.com/user-attachments/assets/0e119365-8e93-4856-b244-1787b7ae66c0) |

# Step 3: Introducing a Mediator (No Multicollinearity)
So now is when things start to become interesting. In this example we introduce our first mediator, which we can think of as performance in Day0, which is basically their practice day. By including this predictor into the model, we can see whether or not performance on the first day can be predictive of Day1, which is baseline day. Additionally, we can see how the measures of DASS can influence performance on Day0 (unadjusted) and performance on Day1 (adjusted). Thus, giving us a really cool opportunity to examine our data more thoroughly and investigate mediation analyses.

#### Generating the data
```
# Set seed for reproducibility
set.seed(123)

# Set population parameters
b0_Y = .6
b0_M = .4
b1 = -.05 # Keep these the same (beta estimates; they are the total effect)
b2 = -.06
b3 = -.04
a1 = -.07 # pathways a
a2 = -.06
a3 = -.03
b =   0.2 # pathway b (only 1)
e_sig = .08
y_sig = .08 # more appropriate for this type of model
c_prime1 = b1 - (a1 * b)
c_prime2 = b2 - (a2 * b)
c_prime3 = b3 - (a3 * b)

# Step 1: Generate synthetic data
n <- 5000  # Sample size

# Create a correlation matrix (moderate correlations)
cov_matrix <- matrix(c(
  1.0, 0.5, 0.4,
  0.5, 1.0, 0.55,
  0.4, 0.55, 1.0
), nrow = 3)

# Generate predictors from multivariate normal distribution
predictors <- mvrnorm(n, mu = c(0, 0, 0), Sigma = cov_matrix)

# Create data frame with new variable names
data <- data.frame(
  x1 = predictors[, 1],  # anxiety
  x2 = predictors[, 2],  # depression
  x3 = predictors[, 3]   # stress
)

# Generate a Mediator variable
data$m <- b0_M + a1 * data$x1 + a2* data$x2 + a3 * data$x3 + rnorm(n, 0, sd = e_sig)

# Generate a linear predictor with noise + Mediator
data$y <- b0_Y + b1 * data$x1 + b2 * data$x2 + b3 * data$x3 + b * data$m + rnorm(n, 0, sd = y_sig)

# Force the outcome to be between 0 and 1
data$y <- pmax(0, pmin(1, data$y))
```
#### Running the model through Lavaan
```
# Specify the mediation model
model <- '
  # Direct effects on mediator 
  m ~ a1*x1 + a2*x2 + a3*x3
  y ~ c1*x1 + c2*x2 + c3*x3 + b*m # b*m is the mediator
  
  # Covariances among predictors
  x1 ~~ x2
  x1 ~~ x3
  x2 ~~ x3
  
  # Indirect effects (mediation)
  ind_x1 := a1 * b
  ind_x2 := a2 * b
  ind_x3 := a3 * b
  
  # Total effect
  tot_x1 := c1 + (a1 * b)
  tot_x2 := c2 + (a2 * b)
  tot_x3 := c3 + (a3 * b)
  
  # Mediation effect
  medProb_x1 := ind_x1/tot_x1
  medProb_x2 := ind_x2/tot_x2
  medProb_x3 := ind_x3/tot_x3
'

# Fit the model
fit <- sem(model, data)
```
#### Visualizing the output
```
# Visualize the standardized betas
m  <- matrix(c("x1", "m", NA,
               "x2", NA, "y",
               "x3", NA, NA), byrow = TRUE, 3, 3)

plot <- semPaths(fit, 
                 whatLabels = "std", # standardized + pretty
                 edge.label.cex = 1.4, # Makes loadings and errors larger
                 layout = m, # Uses specified matrix layout
                 sizeMan = 9, # Size of boxed
                 border.width = 3, # Thickness of box borders
                 label.cex = 1.4, # Size of letters inside boxes
                 edge.color = "black", # Makes all lines black
                 edge.width = 3, # Make the lines thicker
                 curve = 4, # Add curvature to double-headed arrows
                 mar = c(5, 12, 5, 8) # Ensure semPaths respects margins (D L U R)
)

# Move the residual variance of the mediator
my_rotate_resid_list <- c(m =  90)
plot2 <- rotate_resid(plot, my_rotate_resid_list)

# Show the covariances as curves
my_curve_list <- c("x3 ~~ x1" = -4.5,
                   "x2 ~~ x1" = -4.5,
                   "x2 ~~ x3" = -4.5)
plot3 <- set_curve(plot2, my_curve_list)

# Add asterisks
plot_asterisks <- mark_sig(plot3, fit)
plot(plot_asterisks)

# view the output standardized
parameterEstimates(fit)
standardizedSolution(fit)
```
So now we have introduced a new variable into the dataset, which is a mediator (m). The purpose of this dataset is to essentially have relationship between the three predictors and the outcome. The relationships were specifically designed to make the interpretation something that would make sense with real data- so let's begin in exploring what this is. 'm' is supposed to represent performance in a practice task while y is the performance for the full version of that task. With that in mind, we would expect these variables to be correlated, which would mean that people who initially did well on the practice version probably also did well on the real version. Additionally, we would expect that people with higher anxiety, depression, or stress would do poorer on the Day0 task that people lower on these traits- thus we would expect a negative correlation in this regard. Looking at the correlation table, we see that we have simulated data that captures those same relationships we would expect. 'm' strongly and negatively correlate with the predictors, just like 'y' does, additionally we have moderate correlations among the predictors since we would expect them to be correlated in the real world.

| Descriptives | Covariance | Correlation |
|--------------|------------|-------------|
| ![Screenshot 2025-06-23 at 8 13 05 PM](https://github.com/user-attachments/assets/35a1754f-a231-4b61-9e6e-28dc254d186a) | ![Screenshot 2025-06-23 at 8 21 04 PM](https://github.com/user-attachments/assets/77c7ecb3-d13c-47a2-a623-e58f116cfc4f) |  ![Screenshot 2025-06-23 at 8 21 19 PM](https://github.com/user-attachments/assets/ccae9280-bf57-40b5-b3c0-69e8a3e760c8) |

We are just going to focus on the results from the **standardized model** since it's the most meaningful. First we noticed that all standardized regression coefficients are significant- thus this shows that:
1. The three stressors are predictive of practice day (Day0) performance (there is a **negative** relationship)
2. The three stressors are predictive of the full task (Day1) (there is also a **negative** relationship)
3. Performance on the practice task is predictive of performance on the main task (**positive** relationship)

We can also look at the residual variance of both the mediator and the outcome and see that a lot of variance is being explained from the three predictors (+ the mediator for the outcome). Therefore this would be a good example of a very strong model, which is **not realistic** of model outputs we would get from real world data. 

| Model Output (Unstandardized) | Model Output (Standardized) |
|-------------------------------|-----------------------------|
| ![Screenshot 2025-06-23 at 8 28 47 PM](https://github.com/user-attachments/assets/39a1c1e1-068d-437e-857d-96165a219a16) | ![Screenshot 2025-06-23 at 8 29 13 PM](https://github.com/user-attachments/assets/8a50081f-a953-4e44-a4ea-da20fd2e097e)|

There is another important component that is not directly mentioned by the path diagram and that is the **indirect effects**. These estimates represent the product of pathway a (mediator regressed on the predictor) and pathway b (outcome regressed on mediator after controlling for predictor). While we can calculate these by literally multiplying estimates in our path diagram, we won't know if they are significant or not. In the model we have specified to estimate the indirect effects, do hypothesis testing on them, and report the mediation proportion for each predictor. We see below that the indirect effects are in fact significant and negative. I am honestly not sure if they are worth interpreting in this context, maybe interpreting mediation effects makes more sense in analyses with different data types - not for this specifically. 

| Standardized Indirect Effects |
|-------------------------------|
| ![Screenshot 2025-06-23 at 8 39 52 PM](https://github.com/user-attachments/assets/add9c477-a8be-40e4-aa33-e632b9ec9711)|

