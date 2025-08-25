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

# Obtain the estimates slopes (using emtrends())
emtrends(m2,~ health, null = 0, var = "age", infer = TRUE, adjust = "mvt") 
emtrends(m2, pairwise~ health, var = "age", infer = TRUE)$contrast # contrast comparing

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

| Simple Slopes Linear | Simple Slopes Non-Linear |
|----------------------|--------------------------|
| <img width="533" height="451" alt="Screenshot 2025-08-24 at 10 11 54 PM" src="https://github.com/user-attachments/assets/439ebae8-cb16-43d2-a1f8-524e83dd9205" /> |  <img width="533" height="451" alt="Screenshot 2025-08-24 at 10 12 06 PM" src="https://github.com/user-attachments/assets/f40d5068-7795-493e-85ac-acaf3d557c83" /> |

- Above we used the `plot_model()` function to basically generate simple slopes, which are the predicted values of wage for every one unit of the continuous variable 'age' for all levels of the factor 'health'.
- There is something very important here to realize and that is that the model s do exactly what you specify- in one case a linear model was specified, which was inappropriate since we can clearly see that the relationship is non-linear and that this make the most sense with real life (as people get really old wages either stagnate or go back down, it can't keep increasing). 

| Linear Model `emmeans()` | Linear Model `emtrends()` |
|--------------------------|---------------------------|
| <img width="666" height="456" alt="Screenshot 2025-08-24 at 10 37 03 PM" src="https://github.com/user-attachments/assets/3a460cbf-9660-4d8f-807a-62f670222fc7" /> | <img width="646" height="250" alt="Screenshot 2025-08-24 at 10 36 41 PM" src="https://github.com/user-attachments/assets/6c507fdf-f898-4a3c-937e-d319e7cba085" /> |

- When doing follow up tests for a categorical x continuous interaction, it looks like we can take both the `emtrends()` `and emmeans()` approach. In the `emtrends()` approach, we can calculate simple slopes **BUT THIS IS VERY TRICKY**. For starters, we need to recall on information we learned, and set 'null = 0', this is because the 'adjust' for the several comparisons will not work without it (still not sure if this is the correct way or not- this is what makes sense to me- should verify by using another simple slopes analysis package). In addition, this code to work we cannot specify 'pairwise' before the '~'. However, if we are interested in the $contrast part, where we pairwise compare slopes to each other, then we will need to respecify `emmeans()` to include the 'pairwise' and remove the 'null' argument. 
- In the `emmeans()` output, we specified it by inserting 'cov.reduce = range', which makes the output produce 4 means that represent the min and max values for both continuous predictors. If we had no specified this then only two means would be produced, which would have been the average of each predictor. Anyway, with these four means we can do pairwise contrasts to see if there are significant differences between each other.
- I am not really sure which approach here is the best or if they are both viable. I think in terms of the literature, **simple slopes** would be the way to go, but I can also see how doing mean comparisons between factors of a level at specific locations of the covariate can be useful- it would basically be like comparing adjusted means at (-1 SD, mean, +1 SD) of the covariate- that seems reasonable- but the example with 'cov.reduce = range' does not seem reasonable, it is too extreme. 

| Non-Linear Full `emmip()`| Non-Linear Partial `emmip()` |
|--------------------------|------------------------------|
| <img width="505" height="454" alt="Screenshot 2025-08-24 at 10 57 05 PM" src="https://github.com/user-attachments/assets/7b85503c-1327-484b-94b9-b63d21b6aaf4" /> | <img width="505" height="454" alt="Screenshot 2025-08-24 at 10 57 19 PM" src="https://github.com/user-attachments/assets/f65b0d2e-d640-4d61-9c53-c1149a38407d" /> |

- Above we show how we can specify the `emmip()` function to basically reproduce what we created using `plot_model()`, additionally we can also change the specifications to include means of the factor levels at three specific values of the continuous covariate. 
- The point here is to reiterate that `emmip()` is really just an extension of `emmeans()` but as a plot- so we understand how one works, especially in the context of treating a continuous variable as a 'pseudo-factor', then that can help us understand the different ways we can go about the follow-up analysis.
- Visually from lookin at the plot, which is specified the same way we will specify the `emmeans()` function for the follow up test, we can clearly see that the interaction between age and health is due to how there is a boost in wages in people with very good health who are 45 years old and 65 years old. This boost is however not present in those who are 25 years old. 

| `emmeans()` analysis approach 1 | `emmeans()` analysis approach 2 |
|---------------------------------|---------------------------------|
| <img width="635" height="582" alt="Screenshot 2025-08-25 at 1 37 46 AM" src="https://github.com/user-attachments/assets/dc336591-ce24-4172-b9b1-275af762d996" /> | <img width="641" height="599" alt="Screenshot 2025-08-25 at 1 38 10 AM" src="https://github.com/user-attachments/assets/c23ac0d8-1ef0-4cbb-8722-3074a542bea2" /> |

- In both analysis approaches, which only differ by what the facet factor is, we see that there is a table for the estimated means and another table for the  pairwise comparisons. Both tables produces exactly 6 means, which is in response to using the argument 'at  = list(age = c(25, 45, 65))', essentially turning the continuous covariate into a pseudo factor with three levels- thus 2 x 3 = 6 means. However, the distinction is the nested properties of the 6 emmeans. On the output to the left, age levels are nested within the levels of health (2 of them) and on the output to the right, health levels are nested within the levels of age (3 of them). Therefore the contrasts for the left side produce 6 pairwise comparisons while the contrast to the right produces 3 pairwise comparisons. 
- From the two approaches, the one that makes the most sense to interpret is that of the output to the right, especially since that was the approach we took when interpreting the plot that was specified the same way using `emmip()`. Therefore, with these results we can state that higher wages are associated with very good health compared to good or less health, but only at ages 45 and 65. This difference is not present in the age of 25.

### Part 3: Numeric x Numeric Interaction (Linear)
```
## Part 3: Numeric x Numeric interaction (version 1- linear)
m3 <- lm(mpg ~ hp * qsec, mtcars)

# Plot the information
plot_model(m3, type = "pred", terms = c("qsec","hp")) + theme_classic()
emmip(m3, hp ~ qsec, cov.reduce = FALSE) + theme_classic()

# Make a more meaningful plot by plotting slopes for a few values of the other predictor
emmip(m3, hp ~ qsec, CIs = TRUE, dodge = 1, 
      at = list(hp = c(50, 150, 250),
                qsec = c(14, 17, 20))) + theme_classic()

# Simple slopes Analysis
library(interactions)
sim_slopes(m3, pred = qsec, modx = hp, johnson_neyman = FALSE, cond = TRUE)
emtrends(m3, ~ hp, var = "qsec", 
         at = list(hp = c(78.12463, 146.68750, 215.25037)), 
         infer = TRUE)
emtrends(m3, ~ hp, var = "qsec", 
         at = list(hp = c(78.12463, 146.68750, 215.25037)), 
         infer = TRUE, null = 0, adjust = "mvt")

# Pairwise contrasts of slopes
emtrends(m3, pairwise~ hp, var = "qsec", 
         at = list(hp = c(78.12463, 146.68750, 215.25037)), 
         infer = TRUE)$contrasts

# Obtain those few estimates marginal means from both numeric vars to compare
emmeans(m3, pairwise ~ qsec | hp,
        at = list(hp = c(50, 150, 250),
                  qsec = c(14, 17, 20)))$contrasts
```

| Visualizing **LINEAR** Fitted Values Using `plot_model()` and `emmip()` | 
|-------------------------------------------------------------------------|
| <img width="1251" height="650" alt="Screenshot 2025-08-25 at 12 41 31 PM" src="https://github.com/user-attachments/assets/71b07281-d8f1-4a4a-9e5c-45c6b6f5a3ef" /> |

- Above we see three different graphs that are essentially saying the same information. As always, it is just good to graph your model before getting into specifying `emmeans()` directly. These are all outputs of a continuous x continuous interaction. Essentially, the numeric variable specified first is what goes on the x-axis, the y-axis is obviously the the outcome, and then slopes are calculated for different values of the other continuous predictor.
- For our plot to the left, we see three slopes with their 95% confidence interval. It is quick, easy to generate and easy to interpret. Additionally, it mentions the hp values used to generate the slopes- these are values (-1SD, mean, +1SD). 
- The second plot is a **misspecified** `emmip()` plot, where it calculates a slope between 'qsec' and `mpg` for all values of the other covariate, creating a bunch of lines.
- The third plot is a mixture of the two, and will guide how we will specify our `emmeans()` part. Here we see that we are interested in generating **9 means**, and most likely interpret a) simple slopes and b) if the means are significantly different from each other.

| Simple Slopes `sim_slopes()` | Simple Slopes `emtrends()` | Simple Slopes `emtrends()` with adjustments |
|------------------------------|----------------------------|---------------------------------------------|
| <img width="517" height="424" alt="Screenshot 2025-08-25 at 3 30 04 PM" src="https://github.com/user-attachments/assets/f16d0b01-ac3a-4f19-be23-48edaf8a0c1c" /> |  <img width="503" height="143" alt="Screenshot 2025-08-25 at 1 32 16 PM" src="https://github.com/user-attachments/assets/d1f0318d-8d42-4a96-8d85-4460e2aa2d1e" /> |  <img width="529" height="213" alt="Screenshot 2025-08-25 at 1 32 36 PM" src="https://github.com/user-attachments/assets/9593cc6b-7f44-4640-87a0-ada839388632" /> |

- Above we have a simple slope analysis using three different approaches. Simple slopes analysis mean we are testing whether the slopes, which express the relationship between one numeric predictor and the outcome, are significantly different from 0 at specified values of the other continuous predictor. By tradition, the specified values should be -1 SD, mean and + 1 SD values of the other continuous predictor. The output of interest to us are the estimate, which is the slope, and the p-value that corresponds to it. 
- From all three approaches, we see that the estimates are identical, indicating that we specified the information correctly. By far the easiest way to specify this is by using `sim_slopes` from the 'interactions' package, so I recommend that. It also has a 'cond' argument that when set to true will also provide the intercepts for each slope! Which can be very useful too. 
- However, using `emtrends()`, we can also specify a multiple comparison adjustment, which we used "mvt" for- however, I am still not sure if this is necessary or not. 

| Slope Pairwise Comparisons | Emmeans Nested Pairwise Comparisons |
|----------------------------|-------------------------------------|
| <img width="644" height="211" alt="Screenshot 2025-08-25 at 2 51 36 PM" src="https://github.com/user-attachments/assets/0be4d5f0-11fb-4389-bebe-c8d0377befc5" /> | <img width="602" height="422" alt="Screenshot 2025-08-25 at 2 51 53 PM" src="https://github.com/user-attachments/assets/38c2120d-736e-4d9d-bec7-00250de2cabc" /> |

- These are additional statistical approaches that can be done, however the results look better and cleaner when the slopes are **non-linear**. For the `emtrends()` slope pairwise comparisons, we see that the slopes are all significantly different from each other. In the context of this data, this really does not make much sense to interpret I don't think, like we don't gain much value from this. 
- For the pairwise comparisons of the 9 means we specified (-1 SD, mean, +1 SD for both continuous variables), we can see that at hp 150 and hp 250 the means become significantly different from each other. This information does seem useful since it shows how we start to see a difference in 'mpg' between hp at 17 and 20 qsec, but not at 14 qsec!

### Part 3: Numeric x Numeric Interaction (Non-Linear)
```
## Part 3: Numeric x Numeric interaction (version 2- non-linear)
m3_non_linear <- lm(mpg ~ poly(hp,2) * poly(qsec,2), mtcars)

# model comparison
anova(m3, m3_non_linear) # not significant

# Plot the information
plot_model(m3_non_linear, type = "pred", terms = c("qsec","hp")) + theme_classic()
emmip(m3_non_linear, hp ~ qsec, cov.reduce = FALSE) + theme_classic()

# Make a more meaningful by plotting slopes for a few values of the other predictor
emmip(m3_non_linear, hp ~ qsec, CIs = TRUE, dodge = 1, 
      at = list(hp = c(50, 150, 250),
                qsec = c(14, 17, 20))) + theme_classic()

# Obtain those few estimates marginal means from both numeric vars to compare
emmeans(m3_non_linear, pairwise ~ qsec | hp,
        at = list(hp = c(50, 150, 250),
                  qsec = c(14, 17, 20)))
```

**Disclaimer- this part needs work but it is still present to make a point**

| Visualizing **NON-LINEAR** Fitted Values Using `plot_model()` and `emmip()` | 
|-------------------------------------------------------------------------|
| <img width="1251" height="674" alt="Screenshot 2025-08-25 at 4 29 18 PM" src="https://github.com/user-attachments/assets/f7248d20-8475-4ce4-9177-732976063b57" /> |

- Here we see different approaches to visualize the model. The first is the one that I like the best, which is the `plot_model()` function from the 'sjPlots' package. The other plots are from the `emmip()` function. In the middle plot, there are several slopes because the code was not specified correctly, which resulted in a slope for every unique value of the second continuous predictor. In the third plot, we are basically plotting means with 95% confidence intervals at specified locations for both continuous predictors. Essentially, this is how we can visualize using `emmeans()` instead of `emtrends()` to analyze the data. Notice how we did something similar in the linear section and the p-values were identical in the contrasts within the levels of the second predictor. Since we are now modeling non-linear relationships, this will not be the case.
- I cannot confirm or deny if this is the best way to analyze non-linear models, nor do I can to learn at the moment in depth. This is more for educational purposes rather than a strong protocol to follow when doing follow-up tests on significant non-linear interactions.

| Non-linear Pairwise Comparisons Using `emmeans()` |
|---------------------------------------------------|
| <img width="591" height="420" alt="Screenshot 2025-08-25 at 4 34 11 PM" src="https://github.com/user-attachments/assets/cc88218d-6cd2-4f7c-bbbf-1342fb644713" /> |

- Here we see something very interesting. We basically took two continuous predictors and converted them into 9 slopes, each a combination of -1SD, mean, +1SD of both predictors. We then did pairwise comparisons between the means from qsec within the specified levels of hp. We see now that we can get different p-values for these contrasts, due to the fact that it is non-linear. There are no significant findings because technically modeling 'qsec' and 'hp' was not correct to do- the model comparison showed doing that did not increase model fit in anyway.
- However, it was done so because the author of the video did so.

### Part 4: Three-way interactions
```
## Part 4: Three way interactions
m4 <- lm(wage ~ poly(age, 2) * jobclass * health, Wage)
ref_grid(m4)
ref_grid(m4) @ grid

# Plot the model (plot_model and emmip; both are good)
plot_model(m4, type = "pred", terms = c("age", "jobclass", "health")) + theme_classic()
emmip(m4, health ~ age | jobclass, CIs = TRUE, cov.reduce = FALSE) + theme_classic()
emmip(m4, health ~ age | jobclass, CIs = TRUE,
      at = list(age = c(25, 45, 65)), dodge = 5) + theme_classic()

# Example on how we can extend the grid by supplying ourown values to continuous predictors
ref_grid(m4, at = list(age = c(25, 45, 65))) 
ref_grid(m4, at = list(age = c(25, 45, 65))) @ grid

# Do some pairwise contrasts (approach 1- both equivalent)
emmeans(m4, pairwise ~ jobclass | health, by = "age",
        at = list(age = c(25, 45, 65)))$contrasts
emmeans(m4, pairwise ~ jobclass | health + age,
        at = list(age = c(25, 45, 65)))$contrast

# Do some pairwise contrasts (approach 2)
emmeans(m4, pairwise ~ age | jobclass, by = "health", 
        at = list(age = c(25, 45, 65)))$contrasts
```

| Visualizing a Three Way Interaction |
|-------------------------------------|
| <img width="1405" height="625" alt="Screenshot 2025-08-25 at 4 46 53 PM" src="https://github.com/user-attachments/assets/74d1810b-8634-469e-985e-86a7ba3cc1d3" />|

- Again before we start any of the follow up tests, it is good to get a visualization of what our model's fitted values look like, the one that we specified to have a 3-way interaction. Above we visualized the model using three different approaches. One is to use the `plot_model()` function which is the easiest to code for. Then we recreated the same information using the `emmip()` function. Lastly, we changed up the output from `emmip()` to instead show means for three specified values of the continuous covariate (age). 
- This is setting up that the analysis for the follow-up tests will involve means and not slopes- by producing 12 means (2 from health x 2 from job class x 3 from age), where we will pairwise compare them nested within one or even two of the factors we choose. 

| Pairwise Comparisons for Jobclass | Pairwise Comparison for Age |
|-----------------------------------|-----------------------------|
| <img width="559" height="480" alt="Screenshot 2025-08-25 at 4 59 30 PM" src="https://github.com/user-attachments/assets/c0a533a2-9db6-46fe-9c88-343f9e6377e9" /> | <img width="581" height="515" alt="Screenshot 2025-08-25 at 4 59 56 PM" src="https://github.com/user-attachments/assets/b60fbe40-cc03-4680-926c-4a6dc3709aa3" /> |

- Here we have pairwise comparisons, but the way the `emmeans()` was specified has a direct influence in how the pairwise comparisons function and how many are generated. In the first example we specified to generate 12 means, but to do pairwise comparisons within the levels of health and age, therefore the factor that was chosen to have their levels compared was jobclass, which has two levels. Therefore, one contrast was calculated for all level combination of the other two predictors, which equals 6 total pairwise comparisons.
- For the second results, we specified age as the factor to do pairwise comparisons to, within the level combinations of health and jobclass, for a total of 4 level combinations. Since there are three means for age, then that means there will be three pairwise comparisons from the three means for each of the 4 level combination producing 12 pairwise contrasts! This is just to show how you specify emmeans can lead to different types and different numbers of pairwise contrast.
- From these two approaches, the first one seems to make the most sense. However, please note we did nothing to compare for multiple comparison, it does not seem right to run these comparisons without modifying the p-value, not sure just yet how to account for this but there is always the option of extracting the p-values into a vector and doing it there.

### Part 5: Many Levels Within a Factor
```
## Part 5: Categorical x Categorical (Many levels)
m5 <- lm(wage ~ education * jobclass, salary)
ref_grid(m5)
ref_grid(m5) @ grid

# Minimizing results by using pwpm()
emm <- emmeans(m5, ~ education | jobclass)
pwpm(emm, reverse  = TRUE)

# Plot the contrasts
plot(emm, comparisons = TRUE) + theme_classic()
plot_model(m5, type = "pred", terms = c("education","jobclass")) + coord_flip() + theme_classic()
emmip(m5, jobclass ~ education | jobclass, CIs = TRUE) + coord_flip() + theme_classic() 
```

| Using `pwpm` to visualize pairwise comparisons |
|------------------------------------------------|
| <img width="770" height="428" alt="Screenshot 2025-08-25 at 5 07 11 PM" src="https://github.com/user-attachments/assets/dd0ff916-a247-49ab-ab71-8fbb2af94e5f" /> |

- This is another way to visualize pairwise comparisons if you have many levels that you are trying to investigate differences for. We can do this by using the `pwpm` function. Above, you are visualizing 20 pairwise comparisons, 10 that look at the levels of education towards each other in one level of jobclass, and another 10 in the other level of jobclass. 
- This is a little tricky at first to make sense of, but essentially the difference is shown on the bottom left part of the triangle, the p-values indicating significance are on the right part of the triangle, and the estimated means themselves are on the diagonal. I think the trickiest part is corresponding the significant p-values with the pairwise contrast, but looking at the row and column labels does help (ex: College Grad vs < Hs Grad is significant). 

| Visualizing the Estimated Means and Their 95% CI |
|--------------------------------------------------|
| <img width="1347" height="456" alt="Screenshot 2025-08-25 at 5 14 52 PM" src="https://github.com/user-attachments/assets/3e28fb43-bb19-4523-93f0-6367fd1ef87d" /> |

- The three graphs above are all showcasing the same information. Here we see that there are 5 levels for education and 2 levels for jobclass, therefore generating 10 means along with their 95% CI.

