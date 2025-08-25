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

- In this section we will be showing how `emmeans()` can be very useful when investigating **interaction effects**. We will be using data from two different datasets to do this, one is a modified version of the 'Wage' dataset from the 'ISLR' package and the other is the 'mtcars' dataset. The emphasis here is mostly restricted for follow-up analyses, so there will be important steps that are intentionally missing such as exploring the data, graphing relationship between variables, model comparison, interpretation of model estimates, model diagnostics, etc. 
- All of the following information is in the context of having a significant interaction effect- this information will not work if there is not one (or it would be pointless). 
- **Model with two factors**: You can specify 'specs' in the following two ways: 'pairwise ~ factor1 + factor2' or 'pairwise ~ factor1 | factor2'. This distinction is important because it sets up how your estimated means will be compared to each other in the pairwise comparison. For example, in the former, `emmeans()` produces estimated means for all level combinations of the two factors. The contrast section (which was specified by 'pairwise~') will be the size of this fomula: $`k(k-1)/2`$, where $`k`$ is the total number of means
     - So essentially if I have Factor 1 (3 levels) X Factor 2 (2 levels), this will equal 6 means, which will result in 15 pairwise comparisons (6*(6-1)/2 = 15), which is a lot!
     - On the other hand, if we use 'pairwise ~ factor 1 | factor 2', then that will produce the same number of 6 means, but these means would only be compared within the respective levels of the second factor, in other words there will be three pairwise contrasts within one level of factor 2 and another three pair pairwise contrasts within the second level of factor 2, for a total of 6!
- If we find the direction of the comparison (aka the mean difference) to be confusing, we can not specify the 'pairwise~' part and instead run the `emmeans()` output through `pairs(reverse = TRUE)`.
- It is highly recommended once you generate your estimated marginal means, to save them into an object (ex: emm) and then use the `plot()` function on it. This will plot all the marginal means and they 95% confidence intervals, which makes it easier to see how they compare to each other. You can also set the argument 'comparisons = TRUE' within `plot()`.
- Another approach that you can use instead of `plot()` is to use the `plot_model()` function from the 'sjPlot' package. I do like the output, it's the same information as above for the most part.
- **Model with One Factor and One Continuous Covariate**: The first thing you should do is use the `plot_model()` function. It easily shows you the slopes for each level of the factor. 
    - Next, we can use the `emtrends()` function, to obtain the slope estimates for all the levels of the factor. Additionally, we can run pairwise comparisons on these slopes to see if they significantly differ from each other. 
    - Another approach is to use `emmeans()` instead. While you wont be able to estimate slopes like we can when using `emtrends()`, we can instead get means for the level of the factor at specific values of the covariate, almost as if we turned the continuous covariate into a factor. An easy example of doing this would be add the 'cov.reduce = range' argument, which will produce means for the levels of the factor at the min and max values of the continuous covariate. 
    - If we want to be more specific in terms of what values on the continuous covariate we want factor means to be produced, we can use the argument 'at' at specify a list that contains a vector with values of the covariate that will be used to produce estimates. This closely follows the principle that we have discussed about extending the reference grid.
    - What has been mentioned so far also equally applies to models where a predictor was specified non-linearly (ex: poly(predictor, 2)). 
    - While `plot_model()` from the 'sjPlots' is powerful, we can also use the 'emmeans' package version which is called `emmip()`. This function is really good because we can specify if we want to see the slopes for all values of the covariate or for some of them- this can be useful if that is the analysis that ends up occurring- so this plot helps visualize that nicely.
- **Model with Two Continuous Predictors**: Just like before, it is always good to start by using the `plot_model()` function to get a feel for what is going on. When we have two continuous predictors, the function will treat one of them as a factor (kinda) with three levels (-1 SD, mean, + 1 SD) and calculate slopes for those levels. This makes sense and it is pretty efficient. On the other hand, using the `emmip()` function, which is 'emmeans' version is a bit more dangerous since if specified incorrectly will produce slopes for EVERY value of the other continuous predictor- so use with caution. 
    - Obvious when plotting with `emmip()`, we can use the same technique as before to specify the 'at' argument with a list, this time the **list will contain a few values for both continuous predictors** and then plot those values- again it is similar to like plotting information from running `emmeans()` directly instead of `emtrends()`.
    - The author analyzed this information by just using `emmeans()` only and not `emtrends()`, unsure if he forgot to cover it or if its not allowed. With the help of Grok I was able to figure out how to do this analysis using `emtrends()`, so maybe either are appropriate. 
- **Model with a Three Way Interaction**: Just like before, it is very easy to just use the `plot_model()` function directly after creating the model to get a feel about what is going on. We can then follow this up by using `emmip()`, which will require careful specification so we can view the means (with their 95% CI) at specific values of the continuous predictor (x-axis). 
- After that we can run `emmeans()` on the model object and specify it in an interesting way. This time we introduce the argument 'by', which essentially is the same as extending the faceting factor. An equivalent way to specifying this is by using 'pairwise ~ factor 1 | factor2 + continuous'. However, when you have a continuous variable using `emmeans()`, you have to remember to specify 'at' with a list of values for the continuous predictor. This must be done for all continuous predictors specified in the interaction!
- As mentioned in the previous section, if you are working with several levels, which will lead to many pairwise comparisons, we can simply the output by using the `pwpm()` function.

### Part 1: Categorical x Categorical Interaction
```
library(ISLR)
library(emmeans)
library(tidyverse)
library(sjPlot)

# Change the data a bit
set.seed(1)
salary <- Wage %>%
  mutate(age_cat = case_when(
    age < 40 ~ "1. young",
    TRUE ~ "2. old"
  )) %>%
  group_by(education) %>%
  sample_n(40) # Pick 40 samples from each level of education

# Get to know our data
dim(salary)
xtabs(~education, salary)

# Data cleaning
salary$age_cat <- factor(salary$age_cat)
salary$jobclass <- factor(salary$jobclass)

## Part 1: Categorical x Categorical

# Generate a model
m1 <- lm(wage ~ age_cat + jobclass, salary)
m1_int <- update(m1, .~ . + age_cat*jobclass)

# Model comparison
anova(m1, m1_int)

# Obtain the estimated marginal means
ref_grid(m1_int)
ref_grid(m1_int) @ grid
emmeans(m1_int, pairwise ~ age_cat + jobclass, infer = TRUE)
emmeans(m1_int, pairwise ~ age_cat | jobclass, infer = TRUE)
pairs(emmeans(m1_int, ~ age_cat | jobclass, infer = TRUE), reverse = TRUE) # flips mean subtraction

# Plot the estimated marginal mean comparisons
plot(emmeans(m1_int, pairwise ~ jobclass + age_cat, infer = TRUE), 
     comparisons = TRUE) + theme_classic()

# Plot the estimated marginal means (not using emmeans) and their 95% CI
plot_model(m1_int, type = "pred", terms = c("age_cat", "jobclass")) + coord_flip() + theme_classic()
```

| Pairwise Comparisons Between All Level Combinations | Pairwise Comparisons Nested Within Levels of a Factor |
|----------|------------|
| <img width="848" height="432" alt="Screenshot 2025-08-24 at 9 31 19 PM" src="https://github.com/user-attachments/assets/817f15a6-99ed-4928-90e8-7bd00e9a2700" /> | <img width="569" height="467" alt="Screenshot 2025-08-24 at 9 32 51 PM" src="https://github.com/user-attachments/assets/5697a57a-aa57-4b4f-897a-9410d039e786" /> |

- Above we can see the difference between the 'spec' argument as '+' and '|'. In the former pairwise comparisons are carried out between all level combinations of both factors. In the latter, we see pairwise comparisons are done strictly between the means within the levels of a factor. Thus in most cases it would make sense to use the latter than the former- but it really depends (don't know more to say than that). 

| plot() the `emmeans()` object | using `plot_model()` |
|-------------------------------|----------------------|
| <img width="437" height="407" alt="Screenshot 2025-08-24 at 9 37 44 PM" src="https://github.com/user-attachments/assets/f1b756c4-35c8-44ec-a9e4-61fadc63a94b" /> | <img width="437" height="445" alt="Screenshot 2025-08-24 at 9 37 58 PM" src="https://github.com/user-attachments/assets/949e1450-69ee-4972-ae47-3d84e2c0fe34" /> |

- Both plotting approaches above are doing the same thing but **they are both independent of each other**. In one approach, we are directly calculating marginal means using the emmeans() function plus specifying pairwise comparison and then plotting that with `plot()`. In the other we are just using `plot_model()` on the model, completely ignoring any functions attributed to the 'emmeans' package. Regardless, both are good and give you good information about how the means relate to one another plus their 95% confidence intervals. Technically with the `plot()` version you can also tell which means are significantly different from each other- not yet clear on how this works.

### Part 2: Categorical x Numeric Interaction
```
# Specify the data
set.seed(1)
salary <- Wage %>%
  group_by(education) %>%
  sample_n(100)

# Specify a model with a categorical x numeric interaction
m2 <- lm(wage ~ health * age, salary)

# View the estimated slopes (not through emmeans)
plot_model(m2, type = "pred", terms = c("age", "health")) + theme_classic()

# Obtain the estimates slopes (using emtrends()) and compare them
emtrends(m2, pairwise ~ health, var = "age", infer = TRUE) 

# Obtain the mean estimates (using emmeans()) and compare them across different values!!!
emmeans(m2, pairwise ~ health | age, infer = TRUE, cov.reduce = range) 

# Create a new model with age being non-linear
m2_non_lin <- lm(wage ~ health * poly(age,2), salary)

# Model comparison
anova(m2, m2_non_lin)

# View the estimated slopes (not through emmeans)
plot_model(m2_non_lin, type = "pred", terms = c("age", "health")) + theme_classic()

# We can also view this information using emmip() function; from emmeans() package
emmip(m2_non_lin, health ~ age , CIs = TRUE, cov.reduce = FALSE) + theme_classic()
emmip(m2_non_lin, health ~ age, CIs = TRUE, at = list(age = c(25, 45, 65)), dodge = 5) + theme_classic()

# Get the emmeans contrast of the categorical x numeric interaction
emmeans(m2_non_lin, pairwise ~ age | health, at  = list(age = c(25, 45, 65)))
emmeans(m2_non_lin, pairwise ~ health | age, at  = list(age = c(25, 45, 65)))

```


 



