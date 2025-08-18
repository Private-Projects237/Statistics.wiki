# Overview

We will be summarizing information from [Getting Started With Gamma Regression](https://library.virginia.edu/data/articles/getting-started-with-gamma-regression). However, there will be instances where we divert for a bit. The goal is to have a deep enough understanding of a **gamma regression** to finish the analysis needed for our master's thesis. 

## Part 1: Linear Model (LM) For Gaussian Distribution
- Let’s start by understanding what a normal distribution or Gaussian distribution is. This is a shape that looks like a bell curve that can be described with two parameters. One is the **mean**, which is the highest point or hump in the plot and the other is the **standard deviation**, which is the location where the curve changes from concave up to concave down (**inflection point**). 
- We can use the `dnorm()` and `curve()` function to easily plot a normal distribution curve. 
- We can generate dummy data (an outcome vector) with a normal distribution using the `rnorm()` function. With this function, we can specify the number of values, the mean, and the standard deviation of the vector we are generating. 
- We can use commonly known functions like `mean() `and `sd()` to obtain the mean and standard deviation from this vector of values (our outcome).
- We can then model this outcome using linear models, and in R, that will involve using the `lm()` function. The most common linear models are simple and multiple regression. 
- When we run the model, we can get the output summary using the `summary()` function. To keep things simple, we can run an empty model where only the intercept is specified. The summary output will then provide:
    - The ‘call’ of the model that was run.
    - The unstandardized residuals (equal to the min and max values of the outcome when centered).
    - The estimated intercept with significance testing (identical to the sample mean).
    - The residual standard error (the standard deviation of the residuals)
    - The degrees of freedom (it will be the sample size minus one, since we are estimate the intercept).
- The symbols used to represent these are μ for the population mean and σ for the population standard deviation. 

```
# Visualizing a normal distribution
curve(dnorm(x, mean = 2, sd = 1), from = -2, to = 6)

# Generate dummy data (normally distributed outcome)
y <- rnorm(n = 1000, mean = 0, sd = 3)

# Obtaining descriptives
mean(y); sd(y)

# Run a regular linear model using lm()
lm_mod <- lm(y ~ 1); summary(lm_mod)
```
| Normal Distribution | LM Model Output |
|---------------------|-----------------|
| <img width="551" height="424" alt="Screenshot 2025-08-15 at 1 29 53 AM" src="https://github.com/user-attachments/assets/add8ce56-febc-4f45-9197-6f93f6bb48d7" /> | <img width="504" height="243" alt="Screenshot 2025-08-15 at 11 57 49 AM" src="https://github.com/user-attachments/assets/fd56238d-6402-4d9b-86c2-710d940e54b8" /> |

**Model Output Explanation:**
- We see that our residuals look good based on the min, max, and median values. Since min and max are somewhat equidistant from each other, and the median is very close to 0, this shows we have a normal distribution with the intercept in the middle of the values. 
- The estimate of our intercept is 0.04838, which in an empty model represents the mean of our outcome. Additionally, the intercept gets estimated, so it provides significance testing. The p-value is 0.607 is not smaller than 0.05, which means it is not significant. For our purposes this test is meaningless since it is just testing whether the intercept is significantly different than 0.
- The residual standard error is 2.975, which represents the standard deviation of the residuals, or the distance each observation is from the fitted line. Notice this value closely matches the SD that was programed in the `rnorm()` function. 
- Lastly, we have 999 degrees of freedom (df). This is so because our sample size is 1,000 and we estimated one intercept, so this difference produces the df value. 

## Part 2: Generalized Linear Models (GLM) for Gaussian Distribution

- We can also model a normal distribution outcome using the `glm()` function. This is because linear models (LM) are a special case of generalized linear models (GLM).
- When specifying a GLM model, we need to also consider the **error distribution** (basically the distribution of the outcome/response variable) and the **link function** (this changes the scale of the ‘linear combination of predictors’ to match the mean of the error distribution). 
- Therefore, to model a normal distribution using GLM in R, we will need to specify the error distribution as Gaussian (normal) and the link function as identity (keep the scale the same).
- When we run the empty model using `glm()`and print the summary output, we will see:
    - The ‘call’ of the model that was run which includes the error distribution and the link function. 
    - The estimated intercept with significance testing (identical to the sample mean).
    - The **dispersion parameter** (ϕ; the variance of the residuals- this is not true for other types of glms).
    - The **residual deviance** (this is the sum of squares of the residuals).
    - The degrees of freedom (it will be the sample size minus one, since we estimated the intercept).
- One of the biggest differences between the `lm()` and `glm()` models is the introduction of the **dispersion** (ϕ) parameter. This value differs depending on what error distribution is specified. For the a gaussian model, the dispersion value is equal to the variance of the residuals, which just so happens to also equal the variance of the response variable in an empty model. 
    - Var(Y)=ϕ 

```
# Run a linear model using glm()
glm_mod <- glm(y ~ 1, family = gaussian(link = "identity")); summary(glm_mod)

```

| GLM Model Output |
|------------------|
| <img width="520" height="291" alt="Screenshot 2025-08-15 at 12 05 09 PM" src="https://github.com/user-attachments/assets/aec5862d-a0c3-4a66-97d5-f0f85b9637a1" /> |

**Model Output Explanation:**
- The GLM was used on the same outcome that we ran ML on previously.
- The call is important because it tells us a gaussian error distribution was used with an identity link function, which is basically what LM does by default. 
- The intercept produced by this model is identical to the one from ML, same with the p-value.
- There is no 'Residual standard error', instead the model produces the dispersion parameter, which is the variance of the residuals. Meaning that if we take the square root of this value, it will equal the 'Residual standard error' from the ML output (8.85113^(1/2) = 2.975).
- The 'Null Deviance' and the 'Residual Deviance' are identical because we are estimating the intercept only model. The value represents the sum of squares of the residuals.
- There are 999 degrees of freedom because we have 1,000 observations and we estimated one parameter (the intercept). 
- The AIC is an index of model fit, we can use this value later to see if adding predictors improves the model's predictive properties. 


## Part 3: Generalized Linear Models (GLM) for Gamma Distribution

- In cases where the distribution of the outcome is not normally distributed, we can use different types of error distributions and link functions to better capture the distribution of our data. In cases where the outcome distribution is **positive and skewed to the right**, the error distribution would be best captured by the **gamma distribution**, with either an **identity link**, **inverse link** (default), or **log link** function (natural log). Any of these link functions are appropriate- they just change the scale of the estimated parameters, and the scales can all be converted back into their original units by using different transformations. 
- In a Gaussian distribution, we discussed that the parameters of interest are the mean and the standard deviation. You need both to generate this plot. However, in a gamma distribution, we use the parameters **shape** (alpha = α) and **scale** (sigma = σ). 
- The gamma distribution is a bit tricky to visualize because there are different ways for this type of distribution to look like. For example, when shape and scale are both equal to 1, the plot will look like an exponential distribution decreasing from left to right. However, as the value of shape increases, the distribution begins to look more like right skewed data, and eventually when shape gets very large, the data will look normally distributed. 
- Therefore, the main take away from this is that a gamma distribution may or may not be symmetric and may or may not have a hump. Also, it is very tricky to infer what a gamma distribution will look like from shape and scale values. 
- Additionally, it seems possible for a gamma distribution to also model a normal distribution, but there is no point in doing this.   
- To plot a gamma distribution, we can use the `dgamma()` function to create a vector of values that follow a gamma distribution and then plot it using `curve()`.
- Next, it is important to mention that we can convert shape and scale values into the mean and variance of the response variable (the variance part really applies when running an empty model). Here are the formulas to calculate the mean and variance from scale and shape.
    - mean = ασ
    - variance = α$`σ^2`$
- By looking at these formulas, we can see that the mean and variance formulas are pretty similar to each other, so we can see here how having a higher mean value will always produce a larger variance. 
- We can also take this information and solve for shape (α) and scale (σ) in terms of means and variance.
    - α=(mean^2)/variance
    - σ=variance/mean
- Knowing this can allow us to define gamma distributions using means and variances (or standard deviations) by converting these values into shape and scale that will produce the gamma distribution we want. For example, we can define the mean as (m) and the variance as (v) and then use that to calculate shape (m^2/v) and scale (mv). However, in practice this is more of like a fun skill to know rather than something that is essential to know to understand your models. 
- Now let’s use the `rgamma()` to generate a right skewed vector. We can specify the skewness by setting both the shape and scale parameter to 1. We can then run a gamma regression on this outcome using an “identity” link function and it will estimate the intercept in the original units and produce a dispersion parameter (ϕ). This dispersion parameter does not represent the variance of the response variable (technically it’s the variance of the residuals from model but in an empty model both variances are identical) like it did in the Gaussian GLM, this is because when using gamma, the dispersion parameter is related to the variance of the outcome, but not equal to it.
    - Var(Y)=ϕ*μ^2
- Additionally, we can calculate shape from dispersion by using the formula:
    - α=1/ϕ
- Since we now have the value for shape, we can use the formula below to calculate the scale. The mean is the estimated intercept of the model (do not get confused, this symbol represents scale and not the standard deviation of the outcome!). 
    - σ=mean/α   
- Finally, the last thing we want to calculate is the variance of the outcome, and we can do this with the formula below (sigma = scale).
    - Var(Y)=α*σ^2
- In a quick summary, fitting a gamma distribution allows us to better capture the response variable if it is skewed to the right.  Additionally, we can calculate the shape and scale parameters, which are not directly mentioned in the model output, by using information from the dispersion and the estimated intercept. We do this by calculating shape from dispersion and then scale from the intercept and shape.

```
# Visualizing a gamma distribution
curve(dgamma(x, shape = 1, scale = 1), from = 0, to = 20)
curve(dgamma(x, shape = 4, scale = 1), from = 0, to = 40)
curve(dgamma(x, shape = 100, scale = 1), from = 0, to = 200)

# Generate dummy data (gamma distributed outcome)
y <- rgamma(n = 1000, shape = 1, scale = 1)

# Run a generalized linear model using glm()
glm_mod2 <- glm(y ~ 1, family = Gamma(link = "identity")); summary(glm_mod2) 

# Calculate shape and scale from the model (fun trick)
shape = 1/summary(glm_mod2)$dispersion
scale = coef(glm_mod2)[[1]]/shape

# Fitting a gamma on the histogram using calculated shape and scale
data.frame(y=y) %>%
  ggplot(aes(x = y)) +
  geom_histogram(aes(y = after_stat(density)), bins = 30) +
  stat_function(fun = dgamma, args = list(shape = shape, scale = scale),
                color = "red", linewidth = 1) +
  labs(title = "Creating Gamma Distribution Using Calculated Shape and Scale") +
  theme_classic() 
```

| Gamma Distribution Ex: 1 | Gamma Distribution Ex: 2 | Gamma Distribution Ex: 3 |
|--------------------------|--------------------------|--------------------------|
| <img width="527" height="411" alt="Screenshot 2025-08-15 at 2 26 17 AM" src="https://github.com/user-attachments/assets/49ebf4b8-5992-495d-a999-c916755bce5e" /> | <img width="527" height="422" alt="Screenshot 2025-08-15 at 2 26 35 AM" src="https://github.com/user-attachments/assets/e6972fbd-83c3-4c4d-a519-b9767aa767ff" /> |<img width="551" height="435" alt="Screenshot 2025-08-15 at 2 26 49 AM" src="https://github.com/user-attachments/assets/b4ff0b5b-311f-4036-bd9a-f8061a674f03" /> |


| Overlaying Calculated Gamma Distribution Over Outcome | Gamma Model Output |
|-------------------------------------------------------|--------------------|
| <img width="631" height="542" alt="Screenshot 2025-08-15 at 12 35 46 PM" src="https://github.com/user-attachments/assets/93e179bd-71f6-4940-ab10-c84582eae140" /> | <img width="522" height="328" alt="Screenshot 2025-08-15 at 2 28 27 AM" src="https://github.com/user-attachments/assets/f805926c-4b2f-46b7-9373-4bb82abda2e4" /> |


**Model Output Explanation:**
- The call tells us we ran a GLM with a gamma error distribution and an identity link function.
- The intercept gets estimated and we see that it is the same as the sample mean. It also comes with a significance test but it is not important.
- The dispersion parameter is 1.057288, but it does **not** equal the variance of the residuals as we learned from the gaussian model. 


## Part 4: Running a Gamma Model on Income Data (Simple Gamma Regression)

- We will be using the homes dataset which can be read in from statlab in Virginia University. The outcome we are interested in modeling is ‘totalvalue’, which represents the costs of homes within the dataset and yes, this variable is skewed to the right. We will model it using a gamma error distribution and a log link function (natural log). 
- We first start by fitting an intercept only model, which we can use to calculate the shape and scale of the gamma distribution from the estimated intercept and dispersion information from the model output. When we embed this information on top of our ‘totalvalue’ histogram, we see that it does not fit the data well, which indicates that we need to include more predictors (idk why this is important in all honesty- I think it makes more sense to include predictors and then do model comparison)
- We will now fit a model that predicts ‘totalvalue’ from ‘finsqft’, which is how many square feet were finished in the house (how big it is). Once we fit this model, we can compare it to the intercept only model (null model) and see that overall, it is much better at explaining out outcome (ex: lower residual deviance, lower AIC, lower BIC, chi-square test was significant). 
- Interpreting the effect of ‘finsqft’ is very tricky and we will explain in detail why that is the case. The easiest thing to understand is that in our data, there is an effect present from ‘finsqft’ because it is significant. What makes its interpretation difficulty is that it has a multiplicative effect instead of an additive effect. Let’s quickly review what an additive effect means. This is what we see in regular linear models, where a one unit increase in a predictor results in the expected value of the outcome to increase by that beta estimate, aka we are adding that beta estimate to the intercept, it is additive. In our model, we are using a log-link function, which predicts the natural log of the outcome from the linear combination of our predictors, which we can visualize mathematically as:
    - log⁡(μ)=β_0+β_1 x
- Basically, all the math (aka the adding is taking place) is occurring in the natural log scale. To convert this information back into the original units (aka original scale), we can exponentiate them, and this is what the formula looks like:
    - μ=e^(β_0 )×e^(β_1 x)
- Notice how the exponentiated beta estimates are separated with a multiplication sign and not an addition sign. Therefore, if you exponentiate your predictor, then the interpretation of that predictor, which is a multiplier, is how much the intercept will be multiplied by for every one unit increase in that predictor. We can also gain more information by taking that multiplier, subtracting it by one, and the multiplying it by 100. This will give us the percentage increase in the outcome for every one unit increase in the predictor. 
- If we want to predict what the outcome would be at a specific level of the predictor, then we would take that value, multiply it by the beta estimate of the predictor, add that to the intercept, and then exponentiate it to get the predicted value. 
- In R, the functions that will become handy to do this are the `coef()` function which extracts the fixed effects from the model and the `exp()` function that exponentiates them.  
- Lastly, we can create a scatterplot showing the relationship between ‘finsqft’ and ‘totalvalue’ using the `ggplot()` function. In addition, we can exact the predicted or fitted values from our model using the `fitted()` function and then introduce them into our scatterplot using the `geom_line()` function. 

```
# Read in income data
URL <- 'http://static.lib.virginia.edu/statlab/materials/data/alb_homes.csv'
homes <- read.csv(file = URL)

# Outcome distribution
hist(homes$totalvalue)

# Running an empty and simple gamma model
mod0 <- glm(totalvalue ~ 1, family = Gamma(link = "log"), data = homes)
mod1 <- glm(totalvalue ~ 1 + finsqft, family = Gamma(link = "log"), data = homes)

# Model comparison
anova(mod0, mod1); AIC(mod0, mod1)

# Obtain the estimates in original units
exp(coef(mod1)[1])
exp(coef(mod1)[2])

# Plot the relationship between finsqft and totalvalue
homes %>%
  mutate(fitted = fitted(mod1)) %>%
  ggplot(aes(x = finsqft, y = totalvalue)) +
  geom_point(alpha = 0.6) +
  geom_line(aes(y = fitted), color = "red", linewidth = 1) +
  theme_classic()
```

| Summary Output | Plotted Fitted Values |
|----------------|-----------------------|
| <img width="557" height="357" alt="Screenshot 2025-08-15 at 2 31 19 AM" src="https://github.com/user-attachments/assets/da646844-d481-4811-9e91-b3e2eca5c3cb" /> | <img width="546" height="514" alt="Screenshot 2025-08-15 at 2 31 57 AM" src="https://github.com/user-attachments/assets/1acafd17-64bc-4567-85a4-3a55de6610bc" />  |


## Part 5: Running a Gamma Model on Income Data (Multiple Gamma Regression)

- The same logic applies when there are multiple predictors in the model. For this purpose we can also introduce the factor ‘cooling’ (No Central Air vs Central Air) into the model, which will estimate the mean difference between the two levels. We can use model comparison techniques to see whether or not the current model better explains more of the variance than the reduced model, which in our case it does. 
- When we take the `summary()` of the model output we see three coefficients, one for the intercept, one for the effects of ‘finsqft’ and the non-reference level effect of ‘cooling’. Since this is multiple regression, the effects we see represent the expected change in the outcome in the natural log scale after controlling for the effects of other predictors in the model. That’s why if we compare the estimates for ‘finsqft’ between the two models they are different. 
- All predictors in the model are still functioning as multiplicative, and that goes back to how the formula looks like when we change the scale back to the original units by exponentiating them:
    - log⁡(μ)= β_0+β_1 x_1+β_2 x_2
    - μ=e^(β_0 )×e^(β_1 x_1 )  × e^(β_2 x_2 )
- Therefore, whatever value you get for the exponentiated predictor (aka not intercept) will represent the multiplicative effect on the expected value. As we mentioned, we can take the multiplicative effect and subtract it by one and then multiple 100 to calculate the percentage effect change. However, if the multiplicative effect is less than 1, then instead subtract it from 1 and then multiply it by 100 to represent the percentage decrease. This is what we will do for ‘cooling’ since it produced a negative effect.
- We can also plot this information by using the `fitted()` function to produce the fitted values from the model. Then this information can be put into `ggplot()` using the `geom_line()`function. By using `facet_wrap()`, we can see the relationship between ‘finsqft’ and ‘totalvalue’ at both levels of ‘cooling’. 

```
# Add another predictor into the model (dichotomous factor)
mod2 <- update(mod1, . ~ . + cooling)

# Model comparison
BIC(mod1); BIC(mod2)

# Plot the relationship faceted by cooling with three different prediction lines 
homes %>%
  mutate(fitted = fitted(mod2)) %>%
  ggplot(aes(x = finsqft, y = totalvalue)) +
  geom_point(alpha = 0.6) +
  geom_line(aes(y = fitted), color = "red", linewidth = 1) +
  geom_smooth(se = F) +
  geom_smooth(method = "glm", method.args = list(family = Gamma(link = "log")), color = "green", se = F) +
  facet_wrap(~cooling, scales = "fixed") +
  theme_classic()
```

| Model Summary | Model Plotted Fitted Values (Red) |
|---------------|-----------------------------------|
| <img width="620" height="369" alt="Screenshot 2025-08-15 at 2 35 22 AM" src="https://github.com/user-attachments/assets/06909077-f6a9-41ca-a71b-85da1abcc57b" /> | <img width="575" height="527" alt="Screenshot 2025-08-15 at 2 35 45 AM" src="https://github.com/user-attachments/assets/77effb00-553d-474f-9d3b-8446f916cf39" /> |


## Extra:

```
# Create an empty model
mod0 <- glm(totalvalue ~ 1, data = homes, 
            family = Gamma(link = "log"))

# Create an empty model (Gaussian)
mod0_guassian <- glm(totalvalue ~ 1, data = homes, 
            family = gaussian(link = "identity"))

```

| Gaussian Distribution Assumption Model Output | Gamma Distribution Assumption Model Output |
|-----------------------------------------------|--------------------------------------------|
| <img width="541" alt="Screenshot 2024-12-22 at 8 57 39 PM" src="https://github.com/user-attachments/assets/3442b4ea-39df-4d37-b535-7add3f07ec61" /> | <img width="541" alt="Screenshot 2024-12-22 at 8 56 09 PM" src="https://github.com/user-attachments/assets/3551908c-b262-47b6-a9d9-00480f8346ea" /> |

- We can instantly see differences in the output from these models. The assumed distribution of the outcome is present in the Call line and mentioned in the dispersion parameter line. The estimate of the y-intercept are both different- with the guassian model producing the mean of `totalvalue` and the gamma model producing the log of the mean `log(mean(homes$totalvalue)`- this can be further showcased by exponentiating the coefficient to produce the same value `exp(coef(mod0))`

- We can also plot the residuals of the model and compare them

| Residuals of the Guassian Model | Residuals of the Gamma Model |
|---------------------------------|------------------------------|
|<img width="658" alt="Screenshot 2024-12-22 at 9 15 33 PM" src="https://github.com/user-attachments/assets/e5e2309a-bb5b-4630-bebe-04f0506f3bfd" /> |  <img width="658" alt="Screenshot 2024-12-22 at 9 16 14 PM" src="https://github.com/user-attachments/assets/2a7b4404-9f06-4a90-855e-46e08b9e9713" /> |

- While not perfect, we can see that the GLM with the gamma distribution and log link function produced a much better QQ-plot than Guassian.

- Now let's introduce predictors into the model to see how their summary outputs compare.

| One Predictor Guassian Model | One Predictor Gamma Model |
|------------------------------|---------------------------|
|<img width="538" alt="Screenshot 2024-12-22 at 9 26 57 PM" src="https://github.com/user-attachments/assets/a964090a-f471-43c2-a65f-ffcfad6d6a46" />|<img width="514" alt="Screenshot 2024-12-22 at 9 26 10 PM" src="https://github.com/user-attachments/assets/8d730fd4-a916-4b2b-a391-bd59785e2f03" />| 

| Residuals of the Guassian Model 1| Residuals of the Gamma Model 1|
|---------------------------------|------------------------------|
| <img width="561" alt="Screenshot 2024-12-22 at 9 33 38 PM" src="https://github.com/user-attachments/assets/23498ccc-92c4-4fba-be1f-b9a89ca1721e" /> | <img width="561" alt="Screenshot 2024-12-22 at 9 32 55 PM" src="https://github.com/user-attachments/assets/53f38291-5386-4b43-8508-5397499f4b30" />|
| <img width="561" alt="Screenshot 2024-12-22 at 9 39 32 PM" src="https://github.com/user-attachments/assets/a4dc8d6b-29b4-420b-b586-8558193723c8" /> | <img width="561" alt="Screenshot 2024-12-22 at 9 40 25 PM" src="https://github.com/user-attachments/assets/88964c41-b534-4eea-9f20-d9e1344a534e" /> |

- A bit disappointing because the gamma regression still looks a bit bad, but again I still prefer it over the guassian one. But honestly, it looks a lot better when graphing using a histogram (`hist`). When doing so, clearly the gamma is superior.
- We will now create complex models to continue the investigation of differences between the two models
- Using model comparison, we created models that contain the predictors
    - finsqft
    - esdistrict
    - age
    - lotsize
    - condition

| Residuals of the Complex Guassian Model| Residuals of the Complex Gamma Model|
|---------------------------------|------------------------------|
| <img width="561" alt="Screenshot 2024-12-22 at 10 09 27 PM" src="https://github.com/user-attachments/assets/67d686a7-82fc-4e54-b0d4-1c84bbb59eb0" /> | <img width="561" alt="Screenshot 2024-12-22 at 10 08 14 PM" src="https://github.com/user-attachments/assets/d6bba1c1-a33b-4586-8478-9a0c928fbe44" /> |

- It looks like a reason why the model does not fit well is due to outliers. We can use cook's distance to identify outliers and remove them from the respective models.
- A popular formula to identify influential values is to use 4/(N-k-1). Read more about [here](https://rpubs.com/DragonflyStats/Cooks-Distance)

```
# Remove outliers using cook's distance 
N = nrow(homes)
k = length(coef(mod5)) - 2

# Calculate cooks distance
cooks_mod5 <- cooks.distance(mod5)

# Identify influential cases 4/(N-k-1)
influential_mod5 <- which(cooks_mod5 > (4 / (N - k - 1))) 

# Remove the influential cases from the data
homes2 <- homes[-influential_mod5, ]
```

| Residuals of the Complex Guassian Model After Outlier Removal| Residuals of the Complex Gamma Model After Outlier Removal|
|---------------------------------|------------------------------|
| <img width="561" alt="Screenshot 2024-12-22 at 11 34 56 PM" src="https://github.com/user-attachments/assets/1573a41e-b4cc-4a47-944e-72398c38b890" /> | <img width="561" alt="Screenshot 2024-12-22 at 11 34 23 PM" src="https://github.com/user-attachments/assets/b8001cf3-a742-4e24-a9e7-ad9e132f7fa0" /> |

- We can clearly see now after outlier removal that the complex gamma model is superior to the guassian one. `109` influential cases were found for the Guassian while `105` were present for the Gamma, overall this is about a ~3.6% of the data removed, which is not much. 

### How Does Outlier Removal Influence Estimates and Model Fit

| Gamma Model Output With Outliers| Gamma Model Output Without Outliers |
|---------------------------------|-------------------------------------|
| <img width="597" alt="Screenshot 2024-12-22 at 11 42 49 PM" src="https://github.com/user-attachments/assets/9bd6b152-e618-4ad8-a8a3-36a11f317216" /> |  <img width="597" alt="Screenshot 2024-12-22 at 11 43 10 PM" src="https://github.com/user-attachments/assets/e9d97061-1902-4d3b-a52a-c321f1d39d3e" /> |

- We see that removing the outliers did increase the fit of the model (not sure if this is allowed to say). We cannot do a direct model comparison because the number of observations differ, however the AIC looks lower in the model without outliers than in the model where they were kept in. Without getting too specific, it looks like there are more significant predictors on the right side model than on the left. 