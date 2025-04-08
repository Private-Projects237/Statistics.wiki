# Overview

Here we will be explaining effect sizes in the context of regression and then going over ways to calculate/use functions in R.

## Step 1: Create some dummy data

We can simulate what we want our output to be from the models by just creating the outcome variable from the sum of the variables with their manipulated coefficients. So below we will be creating data that will produce the following model with some error

```math

Y = 2 + 1.5X_1 + 0.8X_2 + 2.0X_1X_2 + \epsilon

```

```
# Load in packages
library(ggplot2)
library(car)
library(relaimpo) #calc.relimp

# Create dummy data to fit the model we want
set.seed(123) # For reproducibility

# Number of observations
n <- 100

# Generate two continuous predictors
x1 <- rnorm(n, mean = 0, sd = 1)  # Predictor 1
x2 <- rnorm(n, mean = 0, sd = 1)  # Predictor 2

# Create the outcome with main effects and a significant interaction
y <- 2 + 1.5 * x1 + 0.8 * x2 + 2.0 * x1 * x2 + rnorm(n, mean = 0, sd = 0.5)

# Combine into a data frame
data <- data.frame(y = y, x1 = x1, x2 = x2)

```

## Step 2: Visualize the data

```
# Preview the first few rows
summary(data)

# Descriptive statistics
round(cor(data),2)

# Visualize the relationships
plot(x1,y)
plot(x2,y)
```


| Summary of the data | Variable Correlations | Plot 1 | Plot 2 |
|---------------------|-----------------------|--------|--------|
| <img width="302" alt="Screenshot 2025-04-07 at 10 01 52 PM" src="https://github.com/user-attachments/assets/5ef35de5-2f82-4010-9a5a-dd5cb6f97a67" /> |  <img width="181" alt="Screenshot 2025-04-07 at 10 02 15 PM" src="https://github.com/user-attachments/assets/46e4470b-017e-4558-a8f1-7116cb533c9a" /> | <img width="346" alt="Screenshot 2025-04-07 at 10 02 42 PM" src="https://github.com/user-attachments/assets/8450f9c4-92aa-47e3-9a2a-afaef64a97d5" /> |  <img width="346" alt="Screenshot 2025-04-07 at 10 02 57 PM" src="https://github.com/user-attachments/assets/4a641c42-bb03-4d7c-89ee-fb6ba7ec34a0" /> |


## Step 3: Run Some Model and Get Their Summaries

```
# Run the model
mod0 <- lm(y~1)
mod1 <- lm(y~x1)
mod2 <- lm(y~x1+x2)
mod3 <- lm(y~x1 + x2 + x1*x2)

# View their summaries
summary(mod1)
summary(mod2)
summary(mod3)

# Model comparison
anova(mod0, mod1, mod2, mod3)

# Check for multicollinearity
vif(mod3, type = 'predictor')
```

| Mod1 Summary | Mod2 Summary | Mod3 Summary |
|--------------|--------------|--------------|
|  <img width="510" alt="Screenshot 2025-04-07 at 10 06 55 PM" src="https://github.com/user-attachments/assets/cae83358-0acc-4c12-90d5-0864864dbf7d" /> |  <img width="510" alt="Screenshot 2025-04-07 at 10 07 16 PM" src="https://github.com/user-attachments/assets/ad01cc0b-a7d2-4e61-8efd-1733a08d9d08" /> | <img width="515" alt="Screenshot 2025-04-07 at 10 07 42 PM" src="https://github.com/user-attachments/assets/9f8b9108-96f3-4a72-a07f-288f20963b76" /> |

| Model Comparison | VIF Check |
|------------------|-----------|
| <img width="510" alt="Screenshot 2025-04-07 at 10 38 12 PM" src="https://github.com/user-attachments/assets/291749c6-3954-42bc-9ab7-9761ee9219ee" /> | <img width="218" alt="Screenshot 2025-04-07 at 10 39 17 PM" src="https://github.com/user-attachments/assets/8b4ba8d8-aace-401a-b2c9-556ad34574b8" /> |

## Step 4: Obtaining Effect Sizes (Standardized Beta Coefficients)

```
# Checking the standardized betas
lm.beta(mod1)
lm.beta(mod2)
lm.beta(mod3)

# Calculating the standardizes betas by hand
coef(mod1)["x1"] * sd(x1)/sd(y)
coef(mod2)["x1"] * sd(x1)/sd(y)
coef(mod2)["x2"] * sd(x2)/sd(y)
coef(mod3)["x1"] * sd(x1)/sd(y)
coef(mod3)["x2"] * sd(x2)/sd(y)
coef(mod3)["x1:x2"] * sd(x1*x2)/sd(y)
```

*Calculated standardized betas using the* `lm.beta()` *function*

| SB mod1 | SB mod2 | SB mod3 |
|---------|---------|---------|
| <img width="238" alt="Screenshot 2025-04-07 at 10 41 31 PM" src="https://github.com/user-attachments/assets/b29dc85c-8c16-46af-8aa3-f85f242bb1d6" /> |<img width="301" alt="Screenshot 2025-04-07 at 10 41 46 PM" src="https://github.com/user-attachments/assets/c1fca904-336c-4047-97f7-6bdcae408b98" /> | <img width="402" alt="Screenshot 2025-04-07 at 10 42 03 PM" src="https://github.com/user-attachments/assets/7b8d7a67-0e86-400f-95c0-2c25bf8c8c46" /> |

*Calculated standardized betas using the following rule*

```math
\beta_x = b_x \times \frac{SD_x}{SD_y} 
```
```math
\beta_{x1x2} = b_{x1x2} \times \frac{SD_{x1x2}}{SD_y} 
```

| SB mod1 | SB mod2 | SB mod3 |
|---------|---------|---------|
| <img width="263" alt="Screenshot 2025-04-07 at 10 47 32 PM" src="https://github.com/user-attachments/assets/4af6dd08-ebb6-455a-acbb-2f14f372b963" /> | <img width="278" alt="Screenshot 2025-04-07 at 10 48 09 PM" src="https://github.com/user-attachments/assets/d3d434d7-800f-40fa-aaa4-6493ebac0c95" /> |  <img width="329" alt="Screenshot 2025-04-07 at 10 48 26 PM" src="https://github.com/user-attachments/assets/ad1d0a30-3034-4266-87d8-9c27636e042b" /> |

## Step 5: Obtaining Effect Sizes (Semi Partial Coefficient of Determination R^2)


```
# Check differences in r^2 across models
summary(mod1)$r.squared
summary(mod2)$r.squared
summary(mod3)$r.squared

# Use a function to calculate the semi-partial r^2 (more informative)
calc.relimp(mod2)@lmg
calc.relimp(mod3)@lmg

# Summing the semi-partial r^2
sum(calc.relimp(mod2)@lmg)
sum(calc.relimp(mod3)@lmg)
```


| Model R^2 | Semi-Partial R^2 | Summing Semi-Partial R^2 |
|-----------|------------------|--------------------------|
| <img width="242" alt="Screenshot 2025-04-07 at 11 36 05 PM" src="https://github.com/user-attachments/assets/d08ea434-7e2e-4f35-83ed-d96182e99963" /> |  <img width="258" alt="Screenshot 2025-04-07 at 11 39 10 PM" src="https://github.com/user-attachments/assets/28be43e7-26b6-4711-9ec1-b57d9e58d18f" />  | <img width="258" alt="Screenshot 2025-04-07 at 11 39 53 PM" src="https://github.com/user-attachments/assets/f0da715c-0869-45af-a9a5-27cfe9e48297" /> |

