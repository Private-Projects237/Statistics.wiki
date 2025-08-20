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
- What shape parameters are chosen for the model? Well essentially the shape parameters are trying to accurate capture the mean as best as possible. So if we have a dataset where there are 10 possible correct answers and on average students get 6 out of those 10 answers correct, then the shape parameters will be the average correct response value (shape 1  = 6) and the average incorrect response value (shape 2 = 4). 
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



 




