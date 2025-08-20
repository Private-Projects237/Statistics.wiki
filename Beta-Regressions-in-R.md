# Overview
Here we will be using information from three guides to run Beta regressions. The guides are the following:
1. [PSY504-S24-Beta Regression](https://www.youtube.com/watch?v=fCtHNMiTuV4)
2. [Beta Regression in R](https://topmodels.r-forge.r-project.org/betareg/vignettes/betareg.html)
3. [Beta Regression for Percent and Proportion Data](https://rcompanion.org/handbook/J_02.html).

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
