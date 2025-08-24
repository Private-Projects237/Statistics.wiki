# Overview
This following guide will be using information from several different sources to summarize information on how to use the `emmeans()` from the 'emmeans' package. The goal is to stay very close to the original source material and later created another wiki with the best parts of this comprehensive guide. We have used information from the following resources:

1. [{emmeans} Game Changing R Package Squeezes Hidden Knowledge Out of Models](https://www.youtube.com/watch?v=_okuMw4JFfU)
2. [Don’t Ignore Interactions - Unleash the Full Power of Models with {emmeans} R-package](https://www.youtube.com/watch?v=cqmMNR6x73g&t=189s)

Additionally, we will use default (aka simple and ugly) plotting functions for now. Just because these functions do work and will give you accurate information. You can use your own skills with `ggplot()` to make something more aesthetic in the future but that is not the priority of this wiki page. 


# Part 1: {emmeans} Game Changing R Package Squeezes Hidden Knowledge Out of Models
- The following guide is to get us familiar with using the `emmeans()` function from the 'emmeans' package on the following types of models that **do not include interaction effects**. 
    - **Model 1**: Single factor 
    - **Model 2**: Single continuous variable
    - **Model 3**: One categorical and one continuous predictor
    - **Model 4**: Two factors
    - **Model 5**: Two continuous predictors
- First let's discuss why we should use `emmeans()` and it's basically to give us more information about anova or regression models that the typical `summary()` function does not. 
    - **Example 1**: When running an anova (using the `aov()` function), the `summary()` output will tell you whether or not a factor is significant, but will not give you any more information than that. For example, it will not tell you if the factor levels are significantly different from each other.
    - **Example 2**: When running a simple regression model (`lm()`) with a single factor that has more than two levels, the estimated effects in the `summary()` output only correspond to a reference level, it does not tell you if other levels differ from each other.
    - **Example 3**: The `summary()` output of a linear model with a factor displays an intercept and level effects, it does not directly tell you what the estimated means are for the levels of the factor (however, this can be obtain by **suppressing the intercept**). 
    - **Example 4**: Probably the most important aspect to be aware of is that the `summary()` output **does not control for multiple comparison**. You can, however, extract the p-values and save them into a vector and then adjust them with functions, but this can be tedious or could be forgotten to do entirely.  
- Luckily, all of the problems I mentioned above can be resolved by using the `emmeans()`.
- This function provides the averages, or estimated values, for every level of a factor in a model with their respective **95% confidence intervals** and it also provides **pairwise contrasts**, which are basically the mean differences between all level combinations along with a significance test (aka p values) AND adjust the p-values for multiple comparison (default is Tukey). Additionally, you can `plot()` the output of `emmeans()` if you wanted to.   
- What does emmeans stand for? It basically stands for **estimated marginal means**. It is called this because it produces means that are estimated from the model, **not your real data**. The term **marginal** means that it computes averages for categories, such as the levels of a factor or the overall mean for a continuous variable, just depends on what predictors are specified within the model. 
- All margins of a model are combined within a **reference grid**- this is the foundation for estimated marginal means. Basically, use the function `ref_grid()` on your model, and it will produce categories or values for each of the specified predictors.
    - **continuous predictor**: If you have a continuous predictor in your model then the reference grid for that predictor will be its mean. This is true for all continuous predictors in your model.
    - **factor**: If you have a factor in your model then the reference grid will be the names of the levels of that factor. 
    - **emmeans calculations**: When you have a model with multiple predictors, specifically multiple factors, the reference grid informs you how exactly the estimated marginal means are calculated. They are basically the means of cell means!
- The reference grid is not exhaustive, mainly in the context of continuous predictors. While it only shows you the mean of a continuous predictor, we can technically ask `emmeans()` to provide the estimated mean of the outcome at different values of the continuous predictor (ex: min and max values). For this guide this functions more as providing fitted values than to be used for statistical purposes (more on this later). 
- Now let's discuss how to use `emmeans()`. The function alone has a lot of different arguments within them, that when used can provide a lot of information. We will start by discussing the different inputs or arguments that are available.
    - The `emmeans()` function needs at least two specifications to work. The first is the name of the model (object) and the second is the name of a predictor in the model (specs). The predictor must be specified with a '~' in front of it. The output from this are the estimated means, one for each level of the factor or a general mean for the continuous predictor. In addition to that you will also get the standard error, confidence interval, degrees of freedom, and a 95% confidence interval. 
    - We can view the sample size for each of the level of a factor by including 'calc = c(n = ".wgt.")', which can be useful.
    - We can include 'infer = TRUE' to show us the p-values instead of just the confidence intervals for the means. However, this statistical test does not make sense since it is just compare the mean to the value 0.
    - We can however change the comparison from 0 to something else by using the 'null' argument, for example is we set 'null = 14' then the estimated means will be tested against the value 14 instead of 0.   
    - It is **very important** to note that if you were to change the null to a different value to do some hypothesis testing, that these p-values **will not be controlled for multiple comparison**. Therefore, you can include the argument 'adjust', which will do just that (ex: "mvt", "sidak"). 
- Now that we understand that `emmeans()` is providing estimated means for the levels of factors or for the general mean of a continuous predictor + have familiarized ourselves with the arguments: c('calc = c(n = ".wgt.")'; 'infer = TRUE'; 'null'; 'adjust'), we can discuss the **pairwise comparison** part. As mentioned, we need to specify only two things to get `emmeans()` to work, which is the model (object) and a predictor (specs). Within the argument for 'specs' that required the '~' symbol, we can type 'pairwise' before it, which will generate a new table! This table will represent the **pairwise comparisons** between all level combinations of a factor. This means that the table will not show you the estimated means, but the difference between two of the means, along with the standard error, degrees of freedom, t-statistics and p-value. So this next part will be discussing arguments that correspond to this **contrasts table**.
    - By specifying 'infer = TRUE', the pairwise comparison will also provide 95% confidence intervals, which can be more informative than simply p-values.
    - By default, the multiple comparison will be corrected for using the Tukey method, however it can be change to another test by specifying it in the 'adjust' argument (ex: "tukey", "bonferroni", "none", "BH). 
    - If you don't want to see a large table of information for the **contrasts**, you can use the `pwpm()` function, which will condense all that information into a matrix and remove information related to standard errors or degrees of freedom (p-values are showed).
    - You can change what type of confidence intervals are calculated by specifying the 'level' argument within `emmeans()`.
- Now that we understand that basics of both `emmeans()` when pairwise is specified and when it is not, and how the different arguments correspond to either approach, we can discuss how to use `emmeans()` with models that have more than one predictor. 
- **Model 3 (One Factor and One Continuous Covariate)**: With this type of model, we can specify 'specs' to include the factor or to include the factor and the covariate. It really does not matter- both will give you the estimates for the levels of the factor. However, these estimates are considered **adjusted**, meaning that they are comparisons done at the same level of the covariate. This is great if our data is comparing two groups (levels of a factor) and they both have different means for a covariate- this approach controls for it (disclaimer: the model is what is controlling for this, emmeans just gives you the fitted values in a sense).
- **Model 4 (Two Factors)**: As mentioned, the reason why the **reference grid** is important (`ref_grid()`), is because it tells you all possible cell means that can be calculated. The estimated means that are provided for the levels of one factor, these **marginal means**, are the means of the cell means made by the level combination of factors in your model. Anyway, we can see this when we use `emmeans()` to specify one factor vs specifying two factors, which can be done by using the 'by' argument or by using '|' within the 'specs' argument. When we specify two factors we get many more estimated means, as many as the level combination, and the means of these cell means will equal the marginal means from specifying 'specs' with one factor. 
- **Model 5 (Two Continuous Predictors)**: This overall is a useless model when there is no interaction. We can however use this to get fitted values at different value combinations of both continuous predictors but that's about it. 
- Other information that is pretty cool to know:
    - When working with a continuous covariate, you can use the 'at' function within emmeans and then specify a list of values. This will then provide estimated means of the factor levels at those specified values for the continuous covariate. Additionally, if we want to see estimated means at the min and max values of the continuous covariate, we can use the argument 'cov.reduce = range'. Again this is all functioning more as providing convenient fitted values rather than doing interesting stats. 
    - So far I am being pretty critical using `emmeans()` on continuous predictors because there is very little statistically useful information from getting these values or calculating their pairwise comparisons, HOWEVER, this is not the case when the continuous predictor is **not linear**. That is when we can see some cool and meaningful information like the example below. 
    - Just to double check that your are doing things correctly and that your estimated means, specifically for continuous predictors are being captured accurately (they are by the function is more of whether did you specify the arguments correctly), you can use the `plot_model()` function to double check. It is not super pretty but very accurate! This is very good to use until you have mastery over the `predict()` function and implementing that information into `ggplot()`.
- For this section only some code will be showed that the user can then run on their own- there is no need for figures or graphs since this is more elementary information in general. That will be more useful when running `emmeans()` on models with interactions as of right now this is mostly functioning as simple **pairwise comparisons** between the levels of factors and as **fitted values**. 

### Code to practice on 
```
# Load in packages
library(tidyverse)
library(ggplot2)
library(emmeans)

# data cleaning
d <- mtcars
d$cyl <- factor(d$cyl)
  
## Part 1: Single categorical predictor
# Specify a model
m1 <- lm(mpg ~ cyl, d)

# Emmean functions
ref_grid(m1)
emmeans(m1, ~ cyl)
# emmeans(m1, ~ cyl, calc = c(n = ".wgt."))
# emmeans(m1, ~ cyl, calc = c(n = ".wgt."), infer = TRUE)
# emmeans(m1, ~ cyl, calc = c(n = ".wgt."), infer = TRUE, null = 17, adjust = "mvt")

# Doing pairwise comparisons 
emmeans(m1, pairwise ~ cyl)
emmeans(m1, pairwise ~ cyl, infer = TRUE)

# Changing p-value adjustment method
emmeans(m1, pairwise ~ cyl, infer = TRUE, adjust = "tukey")$contrast
emmeans(m1, pairwise ~ cyl, infer = TRUE, adjust = "bonferroni")$contrast
emmeans(m1, pairwise ~ cyl, infer = TRUE, adjust = "none")$contrast

# Doing single comparisons to a reference
emmeans(m1, ~ cyl, infer = TRUE, null = 14)
emmeans(m1, ~ cyl, infer = TRUE, null = 14, adjust = "mvt")

# A simple matrix with a lot of info
emmeans(m1, pairwise ~ cyl, infer = TRUE, adjust = "tukey") %>%
  pwpm()

# plot the pairwise comparisons with the 95% CI
emmeans(m1, pairwise ~ cyl, infer = TRUE, adjust = "tukey") %>%
  plot()

# Changing the confidence intervals to something else
emmeans(m1, pairwise ~ cyl, infer = TRUE, level = .90, adjust = "tukey")


## Part 2: Single Continuous Predictors
m2 <- lm(mpg ~ hp, d)
ref_grid(m2)
emmeans(m2, ~hp)

# Checking the predicted values for min and max of predictor
emmeans(m2, ~hp, cov.reduce = range)
predict(m2, newdata = data.frame(hp = 52))
predict(m2, newdata = data.frame(hp = 335))

# Update models to capture the non-linear nature (it is curved)
m2.2 <- update(m2, . ~ . -hp + poly(hp, 2))
anova(m2, m2.2)

# Compare the estimated means at specific points in the continuous predictor
emmeans(m2, pairwise~hp, at = list(hp = c(100, 200, 300)), infer = TRUE)
emmeans(m2.2, pairwise~hp, at = list(hp = c(100, 200, 300)), infer = TRUE)
emmeans(m2.2, pairwise~hp, at = list(hp = c(100, 200, 300)), infer = TRUE) %>%
  plot(comparisons = TRUE)

## Part 3: One categorical and one continuous predictor
library(ISLR)

# Specify the model
m3 <- lm(wage ~ jobclass + age, Wage)
ref_grid(m3)

# Obtain overall adjusted means
emmeans(m3, ~ jobclass)
emmeans(m3, ~ jobclass + age)

# Adjusted means within jobclass between specified age values
emmeans(m3, ~ age | jobclass, at = list(age = c(25, 42, 65)))

# Pairwise contrasts within jobclass between specified age values
emmeans(m3, pairwise~ age | jobclass, at = list(age = c(25, 42, 65)), infer = TRUE)

## Part 4: Two Categorical Predictors
m4 <- lm(mpg ~ am + cyl, d)
ref_grid(m4)

# Obtain the predicted marginal means (means of cell means)
emmeans(m4, ~cyl) 
# 4 = 26.1; 6 = 19.9; 8 = 16 

# Obtain predicted cell means
emmeans(m4, ~cyl, by = "am")
emmeans(m4, ~cyl | am, calc = c(n = ".wgt.")) # Sample size
# 4 = (24.8 + 27.4)/2 = 26.1
# 6 = (18.6 + 21.2)/2 = 19.9
# 8 = (14.7 + 17.3)/2 = 16

## Part 5: Two NUMERIC predictors
m5 <- lm(mpg ~ hp + wt, d)
ref_grid(m5)

# Viewing estimated means at min and max ranges
emmeans(m5, ~ wt | hp, cov.reduce = range)

# Plot this
plot_model(m5, type = "pred", terms = c("wt", "hp[52,335]"))

# Running pairwise comparison
emmeans(m5, pairwise ~ wt | hp, cov.reduce = range)
```

# Part 2: Don’t Ignore Interactions - Unleash the Full Power of Models with {emmeans} R-package




