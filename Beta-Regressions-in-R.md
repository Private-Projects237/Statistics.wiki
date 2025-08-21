# Overview
Here we will be using information from three guides to run Beta regressions. The guides are the following:
1. [PSY504-S24-Beta Regression](https://www.youtube.com/watch?v=fCtHNMiTuV4)
2. [Beta Regression in R](https://topmodels.r-forge.r-project.org/betareg/vignettes/betareg.html)
3. [Modeling the interpretation of quantifiers using beta regression](https://lsoenning.github.io/posts/2024-01-11_beta_regression_quantifiers/).

The following sections will be summarizing information that was directly mentioned by each guide- we will be remaining very close to the original source material rather than using our interpretations/approaches.


# Part 1: PSY504-S24-Beta Regression
- This will only cover the first ~20 minutes, since after that the topic changes to complex beta regression (other types of beta models; ex: ZOIB  and Ordered Data) that are appropriate for datasets that have the values 0 and 1. 
- The **beta distribution** is good for modeling rates, proportions, and percentages. In psychology this corresponds well with modeling **accuracy**.
- Using a linear model for this can be problematic, it is better to use beta regression.
- Beta regression works well with modeling rates, proportions and percentages because it is a continuous distribution that takes numbers between 0 and 1 (it cannot take numbers that are 0 or 1). 
- The beta distributions takes two parameters, called **shape 1** and **shape 2**. These parameters control the location, spread and skew of the data. These distributions an all look quite different from each other- we can create skewed and normally distributed data just by changing the parameters. Also applies to creating u and inverse u shapes. 
- What shape parameters are chosen for the model? Well essentially the shape parameters are trying to capture the mean as best as possible. So if we have a dataset where there are 10 possible correct answers and on average students get 6 out of those 10 answers correct, then the shape parameters will be the average correct response value (shape 1  = 6) and the average incorrect response value (shape 2 = 4). 
    - If mean response is 6 correct trials out of 10 total trials
    - Shape 1 (a) = 6 (success)
    - Shape 2 (b) = 4 (failure)
- We can use `ggplot()` and `geom_fuction()` with information from the `dbeta()` to produce different beta distributions. This is very useful to familiarize ourselves with how these distributions can vary. 
- However, the shape 1 and shape 2 parameters are not very intuitive, so it more common to use $`\mu`$ (mu) and $`\phi`$ (phi). Mu is the **mean** and phi is the **precision**. We can formulate shape 1 and shape 2 as a combination of mu and phi. Here is how this would look like:
    - Shape 1: $`\ \ \ a = \mu\phi`$
    - Shape 2: $`\ \ \ b = (1 - \mu)\phi`$
    - Mean: $`\ \ \ \mu = \frac{a}{a+b}`$
    - Precision: $`\ \ \ \phi = a + b`$
    - Variance: $`\ \ \ \mu \times (1-\mu)/(1 + \phi)`$ (Higher $`\phi`$ lower variance (narrower distribution))
- To run a beta regression we will use the `betareg()` function from the `betareg` package. 
- We will be learning how to specify the model by using the `ReadingSkills` dataset in the 'betareg' package.
    - 44 primary school children
    - Accuracy (DV): Score of a test for reading accuracy
    - Dyslexia (IV): A factor with two levels (Yes; No)
    - IQ (IV): A non-verbal IQ z-score
- We first start by using **linear models** (aka multiple regression) to model  accuracy, and we see that only 'dyslexia' is significant. 
- When using the `check_model()` function from the 'performance' package we see that assumptions are violated, we have **heteroskedasticity**. It is tricky to really understand these measures in all honestly, but the takeaways is that this model is inappropriate for this dataset.
- To get around these issues, we use a **beta regression**.
- Here we will model accuracy using a beta distribution with two parameters (mu and phi), and they will get modeled separately, so there will be a mu part and a phi part
    - $`accuracy_i \sim Beta(\mu_i,\phi)`$
- The model that we will end up fitting is similar to that we would expect from a GLM, with a linear combination and a link function on the left side.
    - $`logit(\mu) = \beta_0 + \beta_1iq_1 + \beta_2dyslexia_i + \beta_3dyslexia_i\times iq_i`$
 - We will use a logit link just like we would use in logistic regression. We use this logit link so the values of $`\mu`$ are between 0 and 1. This is the main advantage compared to linear models, since there the predictions will always be outside this range. To understand this, imagine having a logit of 1000, when we use `plogis()` on it the value will always be 1 or less than one and if we have a logit of -1000 this would be turned into 0 or a value slightly larger than 0. The logit of 0 is equal to 50%. 
- We we fit our 'betareg' model, we need to specify two parts. One is the model specification for $`\mu`$, which is on the left side of the '|' and the other is $`\phi`$ (precision) on the right side. So basically, the left side models the **mean component**, predicting accuracy, while the right side is all about $`\phi`$, we can specify both parts however we want.
- There are other link functions available like 'probit', but for now we will use the 'logit' link function. 
- When you use `summary()` on your model output, you will see information related to $`\mu`$ on the top part of the output and information for $`\phi`$ on the bottom part. There are estimates for both parts. This model by default is estimating using maximum likelihood (ML)
- Quick note, the dataset 'ReadingSkills' has 'dyslexia' as effect coded, so when we run our model, the estimates that we will produce will represent this. Meaning that if we change dyslexia to dummy coding and rerun the models our estimates will be different!
- We can use the `model_parameters()` function to just print out the mean related results- tbh it does not add any new information but if we wanted to just focus on that part we can. Also important to remember that for this model the results are in the **logits scale**. This means we can interpret this as logistic regression, the with logits representing log-odds and we can exponentiate them to obtain the **odds ratios**.
- Also important to reiterate that by specifying this model (which also specified estimates for $`\phi`$), that now we have significant effects of 'iq' and 'dyslexia:iq' interaction which were not present in the linear model. 
- There is actually a perk to use the `model_parameters()` to extract the $`\phi`$ (precision) information, and that is that if we set the 'exponentiate' argument equal to TRUE, that it will produce exponentiated values. Theres values are **not odds ratios since the estimates are not logits**. The precision part uses a different link, and that is a **log-link**, which is similar to a **poisson regression**. So the parameters are on the log scale and by exponentiating them we can transform the values back into the original metric. It was not clearly explained what these estimates mean.
-  Next we can use the `avg_predictions()` function from the 'marginaleffects' package. This function takes your model and produces the predicted means aka **marginal effects** of the factor specified in the 'variables' argument. Additionally, these marginal means are back in the response scale, so we will obtain **probabilities not logits**. A simple slope analysis is coming later. 
- Our next step is to do some contrast comparisons, mainly to see if there is a group effect. We can investigate this with the `avg_comparisons()` function, which is also from the 'marginaeffects' package. The mean difference will also be in the response scale (probabilities) and they are interpreted as such. For example, we can literally say that the estimate is the percentage of points in accuracy we would expect from group1 compared to group2. 
- Model comparison is very important, for these models we can't just use the `anova()` function like we are accustom with, instead we need to use the `test_likelihoodratio()` function from the 'performance' package. It will produce a **chi-square statistic** along with a p-value. 
- We can also use the likelihood ratio test (LRT) by using the `Anova()` function from the car package and having type III sums of squares since we have interactions. So this will be the main thing we report from our model.
- Now we can do the **simple slopes analysis** using the `avg_slopes()` function from the 'marginaleffects' package. You will need to specify what is the slope variable and what the factor variable is. Then the output will provide a slope for each level of the factor along with a significant test to see if it is statistically different from 0 or not. 
- We can then use the `ggmeans()` function from the 'ggeffects' package to plot the slopes and standard errors for the levels of the factor- basically we can see our simple slopes accurately and non-linearly. 
- Lastly, we can use model comparison again with the test_likelihoodratio() function to see how specifying the $`\phi`$ portion of the model can lead to a better fit. 

### Varying Beta Distributions
```
# Load in packages
library(ggplot2)

# Well Average Performance data
ggplot() +
  geom_function(fun = dbeta, args = list(shape1 = 7, shape2 = 3),
                aes(color = "Beta(shape1 = 7, shape2 = 3)")) +
  scale_color_viridis_d(option = "plasma", name = "") +
  theme_classic() + 
  theme(legend.position = "bottom") 

# Poor Average Performance data
ggplot() +
  geom_function(fun = dbeta, args = list(shape1 = 3, shape2 = 7),
                aes(color = "Beta(shape1 = 3, shape2 = 7)")) +
  scale_color_viridis_d(option = "plasma", name = "") +
  theme_classic() + 
  theme(legend.position = "bottom") 

# Extremely well average performance data
ggplot() +
  geom_function(fun = dbeta, args = list(shape1 = 10, shape2 = 1),
                aes(color = "Beta(shape1 = 10, shape2 = 1)")) +
  scale_color_viridis_d(option = "plasma", name = "") +
  theme_classic() + 
  theme(legend.position = "bottom") 
```

| Good Average Accuracy | Bad Average Accuracy | Extremely Good Average Accuracy |
|-----------------------|----------------------|---------------------------------|
| <img width="408" height="433" alt="Screenshot 2025-08-20 at 4 31 01 PM" src="https://github.com/user-attachments/assets/0af63dd9-ae37-46a0-ba77-28f8e619dd93" />  | <img width="408" height="433" alt="Screenshot 2025-08-20 at 4 31 15 PM" src="https://github.com/user-attachments/assets/9f933c1f-2cf6-43e7-ad46-f6b9dbf2842e" /> |  <img width="408" height="433" alt="Screenshot 2025-08-20 at 4 31 29 PM" src="https://github.com/user-attachments/assets/924cf0b3-18b5-4079-90a8-73d500752425" />  |


### Getting to Know our ReadingSkills Dataset

```
# load in packages
library(tidyverse)
library(ggplot2)

# Read in the data
data("ReadingSkills", package = 'betareg')

# View the data
str(ReadingSkills)

# Plot the variables
ReadingSkills %>%
  mutate(dyslexia = factor(dyslexia, levels = c("yes", "no"))) %>%
  ggplot(aes(x = iq, y = accuracy, color = dyslexia)) +
  geom_smooth(method = "lm", se = FALSE) +
  geom_smooth(aes(color = NULL), method = "lm", se = FALSE, color = "black", ) +
  geom_point() +
  labs(title = "Relationship Between IQ and Accuracy by Dislexia Status") +
  theme_classic()
```

| `str()` of  ReadingSkills  | `ggplot()` of ReadingSkills |
|----------------------------|-----------------------------|
| <img width="535" height="181" alt="Screenshot 2025-08-20 at 2 36 32 PM" src="https://github.com/user-attachments/assets/4771ed1e-350d-4fef-9c0e-61a23751eae5" />  | <img width="568" height="448" alt="Screenshot 2025-08-20 at 2 37 06 PM" src="https://github.com/user-attachments/assets/44137461-2673-4fba-af0c-746503efdcd4" /> |

- There are 44 observations and 4 variables, bu two of the variables are identical. 
- What is important is that dyslexia by default is **effect coded**
- When we plot the data it looks like the relationship between IQ and Reading Accuracy differs between Dyslexic and non-Dyslexic children. 

### Fitting Linear Models

```
# Load in packages
library(performance)

# Run some linear models
mod1_lm <- lm(accuracy ~ dyslexia, data = ReadingSkills)
mod2_lm <- update(mod1_lm, . ~ . + iq)
mod3_lm <- update(mod2_lm, . ~ . + iq:dyslexia)

# model comparison
anova(mod1_lm, mod2_lm, mod3_lm)

# Check model function
check_model(mod1_lm)
```

| Linear Model Comparison | Model Summary |Best Fitting Model Diagnostics Using `check_model()`|
|-------------------------|-------------|-------|
| <img width="531" height="211" alt="Screenshot 2025-08-20 at 2 43 08 PM" src="https://github.com/user-attachments/assets/90ee395a-f04a-46bf-a50e-aa230b098666" /> | <img width="605" height="376" alt="Screenshot 2025-08-20 at 4 37 31 PM" src="https://github.com/user-attachments/assets/9e7c534c-d7dd-4bd7-8c37-aac7151e0ea6" /> | <img width="500" height="628" alt="Screenshot 2025-08-20 at 2 43 57 PM" src="https://github.com/user-attachments/assets/333a3d03-696d-4f35-bdec-4775b3688eb3" /> |

- We run three models
    - **Model 1**: Accuracy ~ Dyslexia
    - **Model 2**: Accuracy ~ Dyslexia + IQ
    - **Model 3**: Accuracy ~ Dyslexia + IQ + Dyslexia * IQ
- Model comparison shows that **model 1** is the best fitting model.
- When we rung a summary of model 3, we see that there are main effects of dyslexia and iq but not interaction between the two (we are showing the results of this model and not number 1 to make a comparison in the beta regression section). 
- The **model 1** diagnostics tell us the models are not accurate to interpret because the fitted values do not capture the observed data well (figure 1), the linear relationship does not look good (figure 2) and the residuals do not look normal (figure 5). 

### Fitting Beta Models

```
# Load in packages
library(betareg)
library(marginaleffects)
library(car)

# Run some beta models
mod1_bt <- betareg(accuracy ~ dyslexia | dyslexia + iq, data = ReadingSkills, link = "logit")
mod2_bt <- update(mod1_bt, . ~ . + iq)
mod3_bt <- update(mod2_bt, . ~ . + iq:dyslexia)

# Model Comparison
test_likelihoodratio(mod1_bt, mod2_bt, mod3_bt)

# Print out the model summary
summary(mod3_bt)

# Likelihood Ratio test for Main Effects
Anova(mod3_bt, type = "III")
```
 
| Model Comparison  | Model 3 Summary | Model 3 SS III Main Effects |
|-------------------|-----------------|-----------------------------|
| <img width="536" height="156" alt="Screenshot 2025-08-20 at 3 14 24 PM" src="https://github.com/user-attachments/assets/d9d83e23-9800-46d4-b31d-3bc4cc4ed4d0" /> | <img width="590" height="519" alt="Screenshot 2025-08-20 at 3 16 42 PM" src="https://github.com/user-attachments/assets/6899befc-7315-47e1-a03b-44558f3304de" /> | <img width="515" height="192" alt="Screenshot 2025-08-20 at 3 51 45 PM" src="https://github.com/user-attachments/assets/1f87155b-b5f9-4541-9a15-daf59ce6894c" /> |


- Using a likelihood-ratio-test (LRT) we see that **model 3** is the best fitting model.
- In the model summary we see the estimates for the mean $`\mu`$ and for $`\phi`$. Additionally, we also see that all predictors and interactions are significant unlike in the linear models.
- It is important to remember that the estimates for $`\mu`$ are logits (log-odds) while the estimates for $`\phi`$ are just logs. 
- We can look at main effects and interactions using type III sums of squares (this is for the interactions mostly) using `Anova()` which will do it using likelihood ratio tests.  

### Follow up Tests on Beta Models

```
# Load in packages
library(parameters)

# Extracting mu and phi effects
model_parameters(mod3_bt, component = "condition")
model_parameters(mod3_bt, exponentiate = TRUE, component = "precision")

# Predicted Probabilities of Dyslexia Status 
avg_predictions(mod3_bt, variables = "dyslexia")
avg_comparisons(mod3_bt)

# Simple slopes test
avg_slopes(mod3_bt, variables = "iq", by = "dyslexia")
```

| $`\mu`$ and $`\phi`$ estimates | Average Predictions and Contrast of Dyslexia |
|--------------------|--------------|
| <img width="650" height="389" alt="Screenshot 2025-08-20 at 3 31 51 PM" src="https://github.com/user-attachments/assets/7e3d8126-27a7-43c3-a92f-e8ba1228a4c6" /> |  <img width="617" height="290" alt="Screenshot 2025-08-20 at 3 33 11 PM" src="https://github.com/user-attachments/assets/9e68953b-e5e5-4bfa-affc-9f8efa4f13de" /> |

- Here we see the estimates of $`\mu`$ and $`\phi`$, for $`\phi`$ the estimates have been exponentiated so they represent the response scale, which is proportion accuracy. 
- We can also get the average predictions of the levels of a factor, like dyslexia status. These predictions are in the response scales so they are proportions. Additionally, while similar to emmeans they do differ a bit but I am not sure why this is the case. 
- We can also just get the difference between the average predictions, which is basically doing a pairwise comparison between the means of levels. 
- "For 1-unit increase in **iq** there is an increase of 2 percentage points on reading accuracy"
- "Dyslexia decreases reading accuracy by 25% percentage points"


| Simple Slopes with `avg_slopes()`|
|----------------------------------|
| <img width="563" height="179" alt="Screenshot 2025-08-20 at 3 45 06 PM" src="https://github.com/user-attachments/assets/8525b198-b88f-4cd4-8af0-c0f155ded50e" /> |

- Here we calculated the simple slopes, which is basically the slope representing iq and reading accuracy for both levels of dyslexia. We see that it is significant in children withou dyslexia but not significant in children with dyslexia. 
 - "For those with dyslexia, an increase in iq decreases reading accuracy by 2 percentage points, b = .02, SE = 0.01, 95% CI [-0.04, .00], p = .051. However, this is not statistically significant. For those without dyslexia, reading accuracy improves by 10 percentage points for 1 unit increase in iq, b = .10, SE = 0.001, 95% CI [0.027, .163] - = .006"

### Visualizing Interactions

```
# Load in packages
library(ggeffects)

# Visualize interaction for lm and beta model
ggemmeans(mod3_lm, terms = c("iq", "dyslexia")) %>%
  plot(show_data = TRUE)
ggemmeans(mod3_bt, terms = c("iq", "dyslexia")) %>%
  plot(show_data = TRUE)
```

| Visualizing Interaction of Model 3 Linear Model | Visualizing Interaction of Model 3 Beta Model |
|----------|---------|
| <img width="606" height="446" alt="Screenshot 2025-08-20 at 4 04 38 PM" src="https://github.com/user-attachments/assets/5e0eb88b-0eb9-42a9-98bd-b1a301c41b83" /> | <img width="606" height="446" alt="Screenshot 2025-08-20 at 4 13 06 PM" src="https://github.com/user-attachments/assets/d00fb270-0a3b-4ca5-859a-93773271c3f2" /> | 

- Here we can see the interaction using the `ggemmeans()` function. Basically we see that iq does influence reading accuracy performance for non dyslexic children but it has no influence on dyslexic children. We can interpret this as dyslexic children having some type of reading problem that affects all children regardless of what their IQ is. 

# Part 2: Beta Regression in R

- If a dependent variable is in the **standard unit interval (0,1)**, then a common way to analyze it in the past was to transform the response by using the logit, this would allow the analyst to use a standard linear regression.
- The biggest problem with this is that these types of data tend to produce heteroskedasticity, which violates the assumptions of OLS. Basically this means that they display more variation around the mean and less near the lower and upper limits. Also, it looks like the distribution of proportions are asymmetric, basically meaning that it is not common to have normally distributed proportions. 
- However, this can all be modeled pretty accurate using beta distributions, especially since the parameters of these distributions can allow left and right skewed data and flat shape like in uniform density. 
- Beta regressions use maximum likelihood and are similar to GLMS because they also include linear predictor, link function, and dispersion parameter, but technically it is separate from it. 
- In R, we can generate these models using the `betareg()` function from the 'betareg' package. 
- When specifying this model, we need to specify an equation for the mean and another for the prediction- therefore the model will produce two regression matrices, two linear predictors, two sets of coefficients, etc.
- When the $`\phi`$ part is not specified in the model, then essentially there is like a '1' there, I guess like it would just use the intercept and do so in the response scale. However, if the model is specified manually to have a '1', then it will incorporate the intercept again but this time it will be in the log scale (yea very weird).
- The argument 'link.phi' can be used to change the default log link of $`\phi`$ to something else such as "identity" or "sqrt".
- For the mean ($`\mu`$) equation, any link function from the binomial family can be used: "logit", "probit", "cloglog", "cauchit", "log", and "loglog"
- When a model is specified, we can use the `summary()` function to obtain results, but we can also use another functions to get result for the main effects such as `coeftest()` and `waldtest()` from the 'lmtest' package and `linear.hypothesis()` from the 'car' package. If we are interested in likelihood ratio tests for **nested models** we can use the `lrtest()` from the 'lmtest' package. 
- For this section we will be exploring beta regressions using the 'GasolineYield' and the 'FoodExpenditure' datasets.
- If we were to model food/income (rate outcome) using linear models, then we would have issues because our model diagnostics will have heteroskedasticity and skewness, both of which violate the assumptions. However, these problems can be corrected for (partially or fully) by using a beta regression with a log link function (default). 
- However, there are cases where just using a beta regression is not enough to fully remove heteroskedasticity- in these cases we can incorporate predictors for the precision parameter $`\phi`$. If the predictor is significant then this means that it overall improved the model (not sure how or why this works). To be more sure that adding a predictor to $`\phi`$ improve model fit, we can compare that model to one without it using the `lrtest()` function, which runs a likelihood ratio test. The output of $`\phi`$ just from the summary test I think relates to Wald test. 
- To determine what predictors to consider for $`\phi`$, one approach is to look at the plots of the data. For example, in the 'FoodExpenditure' dataset, honestly idk how to explain this, but it seems like we should be able to tell that heteroskedasticity is being caused by the factor persons.  
- Another important component to consider is how to model the **link-function**. This can have a drastic change on the effects of your predictors and whether the $`\phi`$ part needs to be specified at all. For example, in the 'GasolineYield' dataset, we can generate three models.
    - **Model 1**: mean ~ batch + temp (log link)
    - **Model 2**: mean ~ batch + temp (log link) | temp
    - **Model 3**: mean ~ batch + temp (loglog link)
- When comparing these models using `AIC()` or `BIC()`, we see that specifying  'temp' in $`\phi`$ produced a better model than not specifying it. However, when we compare these two models with the **loglog link function**, we see that it performed the best overall and it has no need to specify the $`\phi`$ portion (model comparison using LRT with and without $`\phi`$ specification led to same level of fit).  
- Was the correct link function specified for the model? One approach to generate another model where we include a predictor that is essentially the fitted values of the model in the scale of the link function squared (**not response**). Therefore this model will have one additional degrees of freedom estimated than the previous one. We compare both models using `lrtest()` and if there is no significant difference between the two, then the original model with the specified link function is correct. However, if there is a significant difference between models then that means the link function has been **misspecified**.  
- Another approach to see if one model can do a better job of explaining the data than another is to extract the raw residuals and plot them as a scatterplot. However it is a bit tricky, the raw residuals can be obtained using the `residuals()` function and the 'type' argument needs to be set to "response" to obtain the difference in the response scale units (probability). Then, we need to obtain the absolute value for these residuals and create the scatterplot from both models. Basically, the best model is the one that has residuals closest to a slope of 1. Another way to think about it is to basically graph the absolute values of the raw residuals from both models and the one with the smallest residuals overall is better.
- Another approach which is basically similar (or maybe even the same) as above is to plot the predicted values agains the observed values for each model and visually inspect what regression line appears to better explain the data. 
- This is like a life-hack, I guess. So in the model that we specified a loglog link function, we did not specify anything about $`\phi`$. Therefore, the default phi link function when **it is not specified at all** is in "identity" (or else in the response units). Turns out there are cases where us changing this to "log", which we can do by either writing in `link.phi = "log"` or simply `| 1` in the model will **not change our estimates** but can help with converging issues and/or speed up how long it takes for the model to converge (less iterations).
- We can also kinda cheese which link function might be the best one for the linear predictors of the mean ($`\mu`$). We can basically use the `sapply()` function to specify the same models with different link functions, and then use `logLink()` to get a metric of how good the model is then visually compare them to each other. So this can be a useful approach for a more exploratory approach- however we should also be mindful to also include the squares of the fitted values to check for misspecification.
- We then go over the same 'ReadingSkills' dataset that was covered in part 1.   Here two models are created, one where the outcome is log transformed and then a linear model is run and another where a beta regression is used modeling both $`\mu`$ and $`\phi`$. We notice that in the first model only 'dyslexia' is significant while in the second all predictors including the interaction are significant. Basically we see visually that the beta regression does a much better job at capturing the relationship between iq and accuracy for children without dyslexia than the linear model can. 
- A little shortcut if we want to see the estimates for $`\mu`$ and $`\phi`$ as one table and ignoring everything else we can use the `coeftest()` function. 
- For the following code section we will deviate slightly from the guide by having one section being only for 'GasolineYield' dataset and the other for the 'FoodExpenditure' dataset.

### GasolineYield dataset
```
# Load in the packages
library(betareg)
library(lmtest)

# Load in the GasolineYield dataset
data("GasolineYield", package = "betareg")

# Run some beta regression models
gy_logit <- betareg(yield ~ batch + temp, data = GasolineYield)
gy_logit2 <- betareg(yield ~ batch + temp | temp, data = GasolineYield)

# Do a model comparison
lrtest(gy_logit, gy_logit2)

# Introduce a beta model with a loglog link function
gy_loglog <- betareg(yield ~ batch + temp, data = GasolineYield,
                     link = "loglog")

# Compare all three models
AIC(gy_logit, gy_logit2, gy_loglog)
BIC(gy_logit, gy_logit2, gy_loglog)
logLik(gy_logit); logLik(gy_logit2); logLik(gy_loglog)

# Check for mispecification of the link function
lrtest(gy_logit, . ~ . + I(predict(gy_logit, type = "link")^2))
lrtest(gy_loglog, . ~ . + I(predict(gy_loglog, type = "link")^2))

# Visually check whether loglog produces smaller residuals compare to logit
plot(
  abs(residuals(gy_loglog, type = "response")),
  abs(residuals(gy_logit, type = "response"))
)
abline(a = 0, b = 1, col = "black", lty = 2)

# Modifying the phi link function for less iterations
gy_loglog2 <- update(gy_loglog, link.phi = "log")
summary(gy_loglog)$iterations
summary(gy_loglog2)$iterations
logLik(gy_loglog); logLik(gy_loglog2)
```

| `coeftest()` of beta model 1 | `coeftest()` of beta model 2 | LRT Model Comparison | 
|----------|---------|---------|
| <img width="522" height="348" alt="Screenshot 2025-08-20 at 9 28 35 PM" src="https://github.com/user-attachments/assets/3b1c3d1f-f838-4721-96a1-5600e17056e4" />  | <img width="522" height="348" alt="Screenshot 2025-08-20 at 9 28 51 PM" src="https://github.com/user-attachments/assets/c4d24fd9-6b0e-4159-b7b6-58213ed07b96" /> | <img width="505" height="177" alt="Screenshot 2025-08-20 at 9 29 13 PM" src="https://github.com/user-attachments/assets/c35659f2-9dea-42e4-9225-05807c10f639" /> |

- Above we have the summary outputs (technically the coeftest but it's the same thing) for a model where $`\phi`$ was not specified and for one that it was. Two things to notice from this- the first is that the non $`\phi`$ specified model will still estimate an intercept by default and this estimate will be in the response scale (link = identity). For the second model, the specified estimates by default are in the log link- so this is important to remember and we can clearly see this by how different the estimates are between models.
- The second important thing is that the temp estimate for $`\phi`$ is significant, which hints that this is a better model and this gets concerned with the likelihood ratio test.
- Based on this, we are aware that there is **more precision** with each increase in temperature, meaning that there is more heterogeneity for the response variable when the temperature is lower. 

| `coeftest()` of loglog beta model | Model Comparison |
|-----------------------------------|------------------|
| <img width="517" height="334" alt="Screenshot 2025-08-20 at 10 57 43 PM" src="https://github.com/user-attachments/assets/8e01149d-548a-4782-9082-5336abf055c7" /> | <img width="465" height="273" alt="Screenshot 2025-08-20 at 10 58 07 PM" src="https://github.com/user-attachments/assets/3ee5850c-74de-49b3-99d2-98f430168660" /> |

- Here we introduce a model that did not have $`\phi`$ specified but instead the link function was specified to **loglog**. Since the estimate for $`\phi`$ is in the response scale, it is comparable to the estimate from first beta model above. We see that this new model has a much higher $`\phi`$ value, showing that there is overall more precision.
- When we do model comparison across the three models, we see that the best fitting model is the loglog one based on having a lower AIC, BIC and a higher log likelihood value. Also notice that it has 12 degrees of freedom, so it is also parsimonious. 
- The takeaway from this is that estimating predictors for $`\phi`$ and specifying the link function all directly effect how well your model fits your data, and in some cases specifying the link function alone is good enough and produces a simpler model.

| Investigating Link Function Misspecification |
|----------------------------------------------|
| <img width="571" height="346" alt="Screenshot 2025-08-20 at 11 03 54 PM" src="https://github.com/user-attachments/assets/d28b5eba-df59-4771-9264-d0d6c7e458dc" /> |

- When deciding which link function to use, it is important to test whether or not that it is appropriate. One test that was recommended was to obtain the fitted values of the model in the scale of the link function use (this is done by setting type = "link") and squaring them. Afterwards, we introduce these fitted values into the model, which will function as a predictor. If the inclusion of this estimate produces a better fitting model when using likelihood ratio test, then the chosen link function is inappropriate. However, if the newly specified model performs just as well as the reduced model then the link function is okay.

| Scatter Plot of Model Residuals |
|---------------------------------|
| <img width="597" height="462" alt="Screenshot 2025-08-21 at 2 30 21 AM" src="https://github.com/user-attachments/assets/fc62b4a9-eba2-4cd5-995d-313d81eb8cf6" /> |

- In the sections above, we did a pretty good job establishing that 'gy_loglog' is the best model for this dataset. We showed that by doing model comparison and reporting on the model fit indices which are overall better compared to the other two and that when compared to a model with its fitted values squared as a predictor, that it performed just as well.
- However, we can always learn new ways to further support that 'gy_loglog' is better, and this approach involves to extract the response residuals from the model and take the absolute power. We then do the same thing to another model we want to compare it to. Lastly, we generate a scatter plot with both residuals and introduce a 1 slope line. The model that produces residuals closest to the line is the better fitting model.

| Changing $`\beta`$ link function |
|----------------------------------|
| <img width="500" height="248" alt="Screenshot 2025-08-21 at 2 37 50 AM" src="https://github.com/user-attachments/assets/9a3b6758-c132-447f-a722-d1cd67581890" /> |

- This next section is to show that we can specify the link function that corresponds to $`\phi`$. In this example, we are changing the link function, which by default when no predictors are specified is "identity" to "log", which is the default when a single predictor is directly specified. Doing this does not in anyway improve the fit of the model as seen by looking at the log likelihood values.
- However, in this case where changing it was valuable is that it was able to make the model converge in less iterations than the former- it was reduced to w1 from 51. This shows that this can in some cases help by speeding up the model or making it easier to converge. 

### FoodExpenditure dataset
```
# Load in packages
library(betareg)
library(lmtest)

# Load in the FoodExpenditure dataset
data("FoodExpenditure", package = "betareg")

# Fit a linear model (rate outcome)
fe_lm <- lm(I(food/income) ~ income + persons, data = FoodExpenditure)

# Identify heteroskedasticity
bptest(fe_lm) 

# Fit beta models
fe_beta <- betareg(I(food/income) ~ income + persons,
                   data = FoodExpenditure)
fe_beta2 <- betareg(I(food/income) ~ income + persons | persons,
                    data = FoodExpenditure)

# Model comparison
lrtest(fe_beta, fe_beta2)

# Identify model fit by varying log link functions
sapply(c("logit", "probit", "cloglog", "cauchit", "loglog"),
       function(x) rbind(
         logLik(update(fe_beta, link = x)),
         AIC(update(fe_beta, link = x)),
         BIC(update(fe_beta, link = x))
         ))

```

| Model Fit by Varying Log Link Functions |
|-----------------------------------------|
| <img width="453" height="87" alt="Screenshot 2025-08-21 at 12 28 22 PM" src="https://github.com/user-attachments/assets/ae3e39b0-bac5-480b-af76-9bdd2e19801a" /> |

- Most of this section is redundant to the previous one.
- One cool takeaway here is that we can use the `sapply()` function to generate several beta models with different log-link functions and see how that relates to model fit.

# Part 3: Modeling the interpretation of quantifiers using beta regression
- Beta regression are suitable when the response variable has values between 0 and 1 (but excludes 0 and 1). This author is hinting that if you have binary data that it may be better to use logistic regression rather than creating proportions.
- 


