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
| ![Screenshot 2025-06-23 at 6 11 00 PM](https://github.com/user-attachments/assets/bb89a1ed-8fc8-4d57-a930-47a2a328d371) | ![Screenshot 2025-06-23 at 6 24 55 PM](https://github.com/user-attachments/assets/5ca9b704-7938-479a-97af-b749622da80e) | 
![Screenshot 2025-06-23 at 6 11 34 PM](https://github.com/user-attachments/assets/412dc1be-fa33-4dd3-ab84-7a9497ee1d68) |

First we start by visualizing the unstandardized model. This is telling us the relationship between the predictor and the outcome, after controlling for the effects of the other outcomes, in their original units. The numerator part of the slope (or betas) contains the units of the outcome- which in our case is a proportion. Thus, we can interpret these values as the expected change in proportion for every one unit increase in the level of the predictor. 

| Model Output (Unstandardized) | Model Output (Standardized) |
|-------------------------------|-----------------------------|
| ![Screenshot 2025-06-23 at 6 17 33 PM](https://github.com/user-attachments/assets/7ff8411c-314d-4edb-af47-fcd373ed59d6) | ![Screenshot 2025-06-23 at 6 16 16 PM](https://github.com/user-attachments/assets/519cc73f-20e1-43f5-b9a4-24713e493d0f) |


