# Overview

There has been some confusion about how to incorporate custom follow up tests on the output from emmeans. There are standard ways to do it, which come from built in functions that can be used within `emmeans()` or `contrast()`, however, there is uncertainty if these functions are doing what we expect them to be doing. The goal of this wiki page is to investigate different approaches to comparing the levels of a factor to a reference while trying to recreate those output using `emmeans()` and `contrast()`. Keep in mind, there is a difference between `contrast()` and `contrasts()`!

## Dummy Coding Simple Regression

Dummy coding contrast is used to change the interpretation of the estimated beta values for the levels of the factor to represent differences from a reference level. This means that one level from a factor is chosen to be a reference (by default it will be the first factor ordered alphabetically) and all other levels will have their means (effects) compared to that reference. If the difference is deemed to be significantly different, then we can say there is an effect. We can set which level to be a reference by using the function `contr.treatment()` within `contrasts()`. To demonstrate this we will be using the dataset PUMS from the 'wec' package.

```
# Load the data
library(wec)
data("PUMS")

# Set the dummy contrast with the last level as the reference ('White)
contrasts(PUMS$race) <- contr.treatment(4, base = 4)

# Create a model
mod1 <- lm(wage ~ race, data=PUMS)
```

Since this is a simple linear regression, the beta coefficients directly correspond to the group means of wages for each race. We can demonstrate this as well.

```
c(coef(mod1)[2:4] + coef(mod1)[1], coef(mod1)[1])
tapply(PUMS$wage, PUMS$race, mean)
```

| Output from the model|
|----------------------|
| <img width="396" alt="Screenshot 2025-01-07 at 3 14 33 AM" src="https://github.com/user-attachments/assets/c37389c7-3d8f-4470-8eaa-df7fd29a30f4" /> |

## Dummy Coding Simple Regression Emmeans

Now that we have our model and understand what the dummy contrasts are telling us, let's use `emmeans()` to calculate the estimated marginal means. 

```
# Extract the coefficients of the model
coef(mod1)

# Compare to the contrasts from emmeans
(emm1 <- emmeans(mod1, ~race))
contrast(emm1, method = "trt.vs.ctrlk")
```

| `Emmeans()` Output  |
|-----------------|
|  <img width="433" alt="Screenshot 2025-01-07 at 3 18 43 AM" src="https://github.com/user-attachments/assets/15f24c5f-40d2-4551-ba4b-264673281599" /> |

- Few things to notice, first let's start with the `coef(mod1)` code that extracts the coefficients from the simple linear regression. Again, the y-intercept is the average wage of the reference (white) and the beta estimates are the difference in the mean for that level (race) compared to the reference. The ` (emm1 <- emmeans(mod1, ~race))` command is just calculating the wage means for each level while controlling for the effects of covariates. Since this model includes only one predictor, these means will be identical to that of the sample. The `contrast(emm1, method = "trt.vs.ctrlk")` calls forth the calculated estimated means and then does pairwise comparisons, specifically by comparing each level (race) to the reference (white). Notice that these group mean difference estimates are the same as the coefficients from the model.

## Dummy Coding Simple Regression Part 2

Now let's say we do dummy coding but this time we want the second level of the factor to be the reference. We can do this with `contrasts()` and `contr.treatment`, by setting the base = to level 2.

```
# Create a dummy coding factor (ref = 2)
contrasts(PUMS$race) <- contr.treatment(4, base = 2)

# Create a model with dummy coding 'Black as reference'
mod3 <- lm(wage ~ race, data=PUMS)
```

Now that we have our model, we can recreate its output using `emmeans()` and `contrast()`. We first start by obtaining the estimated marginal means and saving them into an object. Then we can use the `contrast()` function on these means and set 'method = "trt.vs.ctrlk", ref = 2'. This will also compare the means to the second level of the factor. 

```
# Extract the coefficients of the model
coef(mod3)

# Recreate the coefficients using emmeans() and contrasts()
emm3 <- emmeans(mod3, ~race)
contrast(emm3, method = "trt.vs.ctrlk", ref = 2)
``` 

| `Emmeans()` Output |
|--------------------|
|  <img width="445" alt="Screenshot 2025-01-07 at 1 14 20 PM" src="https://github.com/user-attachments/assets/312e981c-b487-443a-a145-b5bb23180cd7" /> |

- Notice the coefficients of the model and the contrasts output from the estimated marginal means are the same. 

## Dummy Coding Logistic Regression

The same concept for dummy coding should also work in logistic regression since it follows the same linear predictor structure as in regular regression- with the exception of a link function added afterwards. Thus, a model with a factor predictor, a binomial outcome, and a logit link function will produce a y-intercept that represents the log-odds of the probability of the reference group being equal to 1. Additionally, the beta estimates will represent the difference between the log-odds of the probability of being equal to 1 for that level minus the y-intercept. We will demonstrate this using data available online. 

```
mydata <- read.csv("https://stats.idre.ucla.edu/stat/data/binary.csv")
mydata$rank <- factor(mydata$rank)

# Create dummy coding contrast with first group as the reference
contrasts(mydata$rank) <- contr.treatment(4, base = 1)

# Create a model
mod1 <- glm(admit ~ rank, data = mydata, family = "binomial")
```

As mentioned, the coefficients will produce the log-odds of the probability of the reference being equal to 1 (y-intercept) and then the log-odd difference of each level (betas) from the y-intercept. Since there are no other predictors in the model- we can use the log-odds to calculate the means of each level.

```
# Save the log-odds coefficients into an object
(coeff <- coef(mod1))

# Confirm these log-odds match the summary coefficients
plogis(c(coeff[1], coeff[1] + coeff[2:4]))
tapply(mydata$admit, mydata$rank, mean)
```

| Output from the model|
|----------------------|
|  <img width="445" alt="Screenshot 2025-01-07 at 5 07 20 PM" src="https://github.com/user-attachments/assets/0d5c3bd9-c9f5-40a2-97ac-241e25cf7dac" /> |

Now we can use the `emmeans()` and `contrast()` to recreate the same information post model creation.

```
# Print out the coefficients from the model
(coeff <- coef(mod1))

# Calculate the estimated marginal means and conduct dummy coding
(emm_logodds <- emmeans(mod1, ~ rank))
(ctrst <- contrast(emm_logodds, method = "trt.vs.ctrl"))
```

| `Emmeans()` Output|
|-------------------|
| <img width="434" alt="Screenshot 2025-01-07 at 5 22 06 PM" src="https://github.com/user-attachments/assets/74be88aa-6783-4934-b121-c6d1d654b439" /> |

From this output we can see that estimating the log-odds for each level and then doing dummy coding produces the same log-odd differences as in the original model!

## Effect (Sum) Coding in Simple Regression

Now we are going to go back to our 'PUMS' dataset except this time we will be doing effect (sum) coding instead of dummy. This type of contrast compares k-1 levels of the factor **not** to one reference level but instead to the grand average of all the levels within a factor. We can create this contrast using the `contr.sum()` function. This will create a matrix where n-1 rows will have 1's on the diagonals and 0's outside of it. The last row will contain only -1's. 

```
# Create an effect coding factor (ref = 4)
contrasts(PUMS$race) <- contr.sum(4)

# Create a model with dummy coding 'White as reference'
mod1 <- lm(wage ~ race, data=PUMS)
```
| Effect Coding Matrix|
|---------------------|
| <img width="200" alt="Screenshot 2025-01-07 at 5 44 48 PM" src="https://github.com/user-attachments/assets/3d365ce6-fcb5-4442-b2a8-ea21b8b8f4ff" />  |
 
```
# Extract the coefficients from the model
coef(mod1)

# Obtain the grand mean (mean of means) of the levels
mean(tapply(PUMS$wage, PUMS$race, mean))
```

| Coefficients and Grand Mean |
|-----------------------------|
| <img width="347" alt="Screenshot 2025-01-07 at 5 49 31 PM" src="https://github.com/user-attachments/assets/504e1d9e-8086-4405-b64c-6a93d0557c86" /> |

- As mentioned, the reference in effect (sum) coding is the grand mean of the levels within a factor- thus this is what the y-intercept represents in the output. We confirmed this by calculating the grand mean of the levels using the `tapply()` function.

It is amazingly simple how we can obtain these contrast differences in `emmeans()` in combination with `contrast()`. Essentially the default for `contrast()` will return these effects, which we can confirm down below. More surprisingly, the output from `emmeans()` **also** returns an effect for the level in the matrix that contains all the -1's!

| Effect Coding Comparison Between Model and `Emmeans()`|
|-------------------------------------------------------| 
|<img width="439" alt="Screenshot 2025-01-07 at 6 02 19 PM" src="https://github.com/user-attachments/assets/7ac3cb81-9113-4bc9-bc14-c68bffe0f224" /> |

- As expected, the y-intercept (grand mean) is not present in the emmeans contrast but we see the other coefficients are present, which represent the difference between that level and the grand mean (reference). Additionally, it also provides the difference between the last level and the reference!


## Effect (Sum) Coding in Simple Logistic Regression

Now let's recreate the same results as above but in a logistic regression. We will go back and use the same dataset found online. 

```
mydata <- read.csv("https://stats.idre.ucla.edu/stat/data/binary.csv")
mydata$rank <- factor(mydata$rank)

# Create effect (sum) conding contrasts
contrasts(mydata$rank) <- contr.sum(4)

# Create a model
mod1 <- glm(admit ~ rank, data = mydata, family = "binomial")
```

Something interesting occurs here that was not present when doing dummy coding with logistic regression. For unknown reasons, with maybe the exception of the nature of maximum likelihood- we have a slight discrepancy between the estimates and the means of the sample. As we already know, effect coding produces beta estimates that are the difference in logodds of the probability of being equal to 1 from the logodds of a reference, which is the logodds of the probability of the grand average being equal to 1. Therefore we would expect the inverse logit function (`plogis()` or `ilogit()`) to produce the grand mean of the levels. In our example we do not get the same number, we are off by ~1%

|Model Output and Grand Mean|
|---------------------------|
| <img width="431" alt="Screenshot 2025-01-07 at 6 21 28 PM" src="https://github.com/user-attachments/assets/a8359a44-964e-4b27-93de-60b3effa6f41" />  |

- Here we see the logodds produced by the model, the inverse logit of the y-intercept and the sample grand mean! There is a difference of 1.43%. 