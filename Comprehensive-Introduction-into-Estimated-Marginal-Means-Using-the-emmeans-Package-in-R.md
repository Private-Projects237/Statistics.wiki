# Overview
This following guide will be using information from several different sources to summarize information on how to use the `emmeans()` from the 'emmeans' package. The goal is to stay very close to the original source material and later created another wiki with the best parts of this comprehensive guide. We have used information from the following resources:

1. [{emmeans} Game Changing R Package Squeezes Hidden Knowledge Out of Models](https://www.youtube.com/watch?v=_okuMw4JFfU)
2. [Don’t Ignore Interactions - Unleash the Full Power of Models with {emmeans} R-package](https://www.youtube.com/watch?v=cqmMNR6x73g&t=189s)
3. [Basics of Estimated Marginal Means](https://cran.r-project.org/web/packages/emmeans/vignettes/basics.html)
4. [Comparisons and contrasts in emmeans](https://cran.r-project.org/web/packages/emmeans/vignettes/comparisons.html)
5. [Interaction analysis in emmeans](https://cran.r-project.org/web/packages/emmeans/vignettes/interactions.html)
6. [Transformations and link functions in emmens](https://cran.r-project.org/web/packages/emmeans/vignettes/transformations.html)
7. [Sophisticated models in emmeans](https://cran.r-project.org/web/packages/emmeans/vignettes/sophisticated.html#lmer)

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

# Part 3: Basic of estimated marginal means
- Estimated marginal means (EMMs) are more appropriate for **experimental** data than for **observational** data. We say this because the `emmeans()` function averages groups together with equal weights, which is similar to how experiments are analyzed (but not observational data). 
- The example to better illustrate this is a Latin square experimental design, where we create 4 x 4 grid, which produces 16 plots. We then use four different fertilizers (treatment), to test which one might be the best one. We have so many plots so we can space out the fertilizer so that it appears only once in one row and one column, which controls for spatial effects. Thus, when we want to test for treatment effects, we just take the average and everything is weighted the same, because why would there be a reason to weight it differently- this is the mathematical logic behind `emmeans()`.
- The 'emmeans' package requires you to fit a model, all of the calculations from `emmeans()` are from the model bot your real data. **Predictions** from the model are used to calculate the EMMs. From this information, we can come to these two conclusions:
    1. If you change the model, that changes the EMMs
    2. If the model fits poorly, the EMMs represent the data poorly (garbage in and garbage out principle).
- To obtain EMMs, use the `emmeans()` function and specify the model you fitted and what factor you are interested in investigating. The factor can be specified as '~factor' or directly as "factor" in the second argument option. The EMMs provided will be in the scale of the response variable, so if in anyway it has been transformed (within the model code line), then that will be mentioned in the `emmeans()` output. 
- We need to make a quick distinction between EMMs and ordinary marginal means (OMMs). While the former represent means that are calculated from predicted values of your model, the OMMs are calculated directly from your real data- so there will be discrepancies between the two. One example of a discrepancy between the two is when there are **uneven** sample sizes among the level combination of the factors. 
    - For example: In the 'pigs' dataset, there are 2-3 pigs in each combination of percent (9, 12, 15, 18) and source (fish, you, skim) groups with the exception of soy-18 (1 pig) and skim-18 (1 pig). The issue is that since there are 3 pigs in fish-18, the calculated cell mean gets weighted as 3/5 while the other two as 1/5, respectively. So when we calculate the OMM, aka the marginal mean, the one with the larger sample size biases the results a bit. This is known as **Sympson's paradox**. However, when we calculate EMMs, this should not occur since they are a result from predicted values of the model. 
- EMMs are derived from the number of factors in your model. The keyword in EMM is **marginal**, which corresponds to the mean of the means. In this case, it is the means of cell means- therefore your EMMs are dependent on the number of factors in your model, since their levels contribute to the calculate of the EMMs. To remind ourselves what these cell means are, we can use the `ref_grid()` function. Notice that for continuous covariates, only their sample mean will be present, but we can extend this to other values if we wanted to (works best with non-linear functions).
- When either running `emmeans()` or before doing it, it is really good and advisable to use `emmip()`, which is a function that contains the same information but displays it as a plot. This is like a prettier version of just using `plot()`, and within `emmip()` we can make customizations to change/expand the reference grid, which then influences the plot. 
- We can do something cool where we can a) be selective about the levels of the factors we want to estimate (influencing how many pairwise comparisons get generated) and how we want to extend/change our continuous covariate (to either create more means for each level of the specified covariate or just change the mean to be calculated at a non-mean point of the covariate). This is done using the 'at' argument where we generate a list and within that list (element names must match predictor names) we specify the levels or values we want the means to be account for. This makes sense, this is literally modifying the **reference grid** to produce the EMMs we want. 
- If the response variable has been transformed, then all calculations for generating the EMMs and their pairwise comparison will be on that same transformation scale- additional the output will remind you of it. If you want to see the EMMs or the comparisons in a non-transformed state, you can specify 'type = "response"' and it will back transform the information. This can be useful when writing up the results. 
- **Note of caution**, if your model includes a covariate plus a transformation of that covariate, make sure on `ref_grid()` that the means correspond to the transformation (some cases it does not)- this is important because failing to do so will result in EMMs calculated in the incorrect spot of covariates, producing unintended estimates and pairwise comparisons that would differ at the mean of all covariates. Again, this can be corrected for using using the 'at' argument by using a `list()` with the names and intended means of the covariates. 
- You have to be careful when using `emmeans()` on a model that was partially specified using information from objects outside the model. `emmeans()` will cause errors unless it is specifically told this. 
- To view your EMMs and their 95% CIs, it is recommended to use the plot() function with 'comparisons = TRUE' argument. As mentioned, `emmip()` is also pretty good too. 
- "It is usually reasonable to regard each "by" groups as a **separate family of tests** for purposes of adjustments". 
- Quick Summary: 
    - EMMs are derived from a model. A different model for the same data may lead to different EMMs. 
    - EMMs are based on a **reference grid** consisting of all combinations of factor levels, with each covariate set to its average (by default)
    - For purposes of defining the reference grid, dimensions of a multivariate response are treated as levels of a factor
    - EMMs are then predictions of this reference grid, or marginal averages thereof (equally weighted by default)
    - Reference grids may be modified using 'at' or other arguments
    - Reference grids and `emmeans()` results may be plotted via `plot()` or `emmip()`
    - Be cautious with the terms "significant" and "nonsignificant", and don't even interpret a "nonsignificant" result as saying that there is no effect. 
    - Follow good statistical practices such as getting the model right first, and using adjusted P values appropriately chosen families of comparisons or contrasts. 

```
# Load in packages
library(tidyverse)
library(emmeans)
library(ggplot2)

# Specify the models
m1 <- lm(conc ~ source * factor(percent), data = pigs)
m2 <- update(m1, . ~ source + factor(percent)) # no interaction

# We see that modeling the outcome linearly is problematic in resid vs fitted plots
plot(m2, which = 1)

# Specify models with inverse() for the outcome
m3 <- update(m1, inverse(conc) ~ .)
m4 <- update(m2, inverse(conc) ~ .) 
m5 <- update(m4, inverse(conc) ~ source + percent) 

# Obtain estimated marginal means for source and percent (separately)
(EMM.source <- emmeans(m4, "source"))
(EMM.percent <- emmeans(m4, "percent"))

# Below we will calculate ordingal marginal means to show SIMPSONS PARADOX
# Comparing with ordinary marginal means (OMMs) on inverse(conc) (Data Descriptives)
library(psych)
aggregate(inverse(conc) ~ source, pigs, mean)$`inverse(conc)` # OMM for source
aggregate(inverse(conc) ~ percent, pigs, mean)$`inverse(conc)` # OMM for percent

# Sample size and means of group cells (Data Descriptives)
xtabs(~ source + percent, pigs)
cell_means <- aggregate(inverse(conc) ~ source + percent, pigs, mean)
pivot_wider(cell_means, names_from = percent, values_from = "inverse(conc)")
```

| Ordinary Marginal Means (OMMs) | Estimated Marginal Means (EMMs) |
|--------------------------------|---------------------------------|
| <img width="399" height="255" alt="Screenshot 2025-08-27 at 3 09 13 PM" src="https://github.com/user-attachments/assets/59c47d06-61bb-47b6-911f-465e8065bf58" />  |  <img width="500" height="327" alt="Screenshot 2025-08-27 at 3 09 51 PM" src="https://github.com/user-attachments/assets/7eaa646c-0c47-4642-a4fd-a727ee68f186" /> |

- Above we can visualize the difference in calculating **marginal means** from the ordinary approach vs the estimated approach. We first need to discuss our data, which has uneven sample sizes, where soy-18 and skim-18 have 1 pig each while fish-18 has 3. This imbalance changes the weight of each cell mean, so that when the marginal mean is calculated, it is biased. For example, we see that the marginal mean of percent (0.03146170 0.02700341 0.02602757 0.02659336), slightly increases from 15th to 18th, even though the overall trend across cell means is to decrease. This is known as **Sympsons paradox**. In the EMMs approach, all cell means are weighted in the same way, therefore the EMMS calculated follow the downward trends for the marginal means of percent that we would except (0.0322, 0.0270, 0.0263, 0.0241). 

```
# Reference grid
ref_grid(m4)
ref_grid(m4) @ grid # short cut to code below + adds sample size
RG <- expand.grid(source = levels(pigs$source), 
                  percent = unique(pigs$percent))
# Reference grid
(RG4 <- ref_grid(m4))
ref_grid(m5)

# Basically convert m5 into m4 kinda, by extending values for the covariate
(RG5 <- ref_grid(m5, at = list(percent = c(9, 12, 15, 18))))

# Let's compare them by plotting each of the reference grids
emmip(RG4, source ~ percent, style = "factor") + theme_classic() # Factors shown
emmip(RG5, source ~ percent, style = "factor") + theme_classic() # Straight line shown
```

| Real Factor vs Forcing Covariate to be a Factor |
|-------------------------------------------------|
| <img width="1204" height="588" alt="Screenshot 2025-08-27 at 3 23 35 PM" src="https://github.com/user-attachments/assets/197b8fe6-29e6-4ed5-ac22-ec31f46b5120" /> |

- As mentioned, we can use the 'at' argument to change the reference grid, which then influences the EMMs calculated. In the example above, we have the plotting of EMMs from two different models, one where 'percent' was modeled as a factor and the other where it was modeled as a covariate. For the latter, we used the 'at' argument to force it into a pseudo factor, which then generates the EMMs at the values 9, 12, 15, and 18 for 'percent'. When we compare the two, we see that there are clear differences- the model with 'percent' as a factor has accurate EMMs while for the other model they still follow a linear prediction path. 

```
# Transformations
emmeans(RG4, "source", type = "response")
emmip(RG4, source ~ percent, type = "response") + theme_classic()

# Plotting model as transformed
library(sjPlot)
plot_model(m4, type = "pred", terms = c("percent","source")) + theme_classic()
emmip(RG4, source ~ percent) + theme_classic()
emmip(RG4, source ~ percent, type = "response") + theme_classic() # back-transformed
```

| `emmip()` to plot back-transformation of EMMs |
|-----------------------------------------------|
| <img width="1190" height="538" alt="Screenshot 2025-08-27 at 3 37 45 PM" src="https://github.com/user-attachments/assets/8ccc0142-9b12-4ae9-8aa8-3c7c4079c1ec" /> |

- For this model, the outcome was specified with a transformation, so that it looked like this `inverse(source)`. As mentioned, `emmeans()` does all of its calculations within the transformed scale of the outcome, which also extends to how it is plotted. 
- We recommended to using `plot_model()` from the 'sjPlot' package, which is accurate in showing the fitted values of the model- however it's limitation is that it does so within the transformed scale. An advantage that 'emmip()' has is that it is able to plot the response variable after being transformed back into its original scale, which is seen above (right plot).

```
# Fitting a model with a quadratic term (non-linear)
m1 <- lm(mpg ~ factor(cyl) + disp + I(disp^2), data = mtcars)
mtcars <- mutate(mtcars, dispsq = disp^2)
m2 <- lm(mpg ~ factor(cyl) + disp + dispsq, data = mtcars)

# Are these models equivalent
AIC(m1, m2) # I think so

# HOWEVER THE EMMS ARE DIFFERENT
emmeans(m1, "cyl"); emmeans(m2, "cyl")

# WHICH ONE IS CORRECT? LET'S LOOK AT ref_grid
ref_grid(m1)
ref_grid(m2)

230.72^2  # Not equal to 68113

# Basically, we need to manually fix the avg for emmeans(m2), since the avg for dispsq is wrong
ref_grid(m1)

# Fixing m2
emmeans(m2, "cyl", at = list(disp = 230.7, dispsq = 230.7^2))
``` 

| Problematic EMMs in 'm2' | Corrected EMMs in 'm2' |
|--------------------------|-------------------------|
| <img width="353" height="407" alt="Screenshot 2025-08-27 at 3 44 06 PM" src="https://github.com/user-attachments/assets/593aa298-0c1a-46b9-938c-8c93d9e3e976" /> | <img width="507" height="158" alt="Screenshot 2025-08-27 at 3 45 51 PM" src="https://github.com/user-attachments/assets/69df6a25-8172-44d2-a69c-7da187928fcc" /> |

- Above we demonstrate a very specific problem that occurs when we model the same predictor twice except in one instance it has been transformed in some way (ex: the square of the predictor). We need to be careful with this because sometimes the square root of the sample mean of the squared predictor will **deviate** from the regular non-squared mean predictor. This is bad because EMMs are calculated properly when everything it as its mean, and since the covariate is the same in a sense, they need to homogenize, and by that the square predictor must correspond to that of its non-transformed self. We did that above by using 'at' and it fixed the issue. 

```
# Graphical displays
m3 <- lm(mpg ~ disp * cyl, data = mtcars)
ref_grid(m3)
EMM3 <- emmeans(m3, ~ cyl | disp, 
                at = list(cyl = c(4,6,8), disp = c(100, 200, 300)))

# Plotting the EMMS with their 95% CI
plot(EMM3, comparisons = TRUE, xlab = "Estimated Miles Per Gallon (MPH)") + theme_classic()
```

| Visualizing EMMS, heterogeneity in their 95% CI, and Comparisons Conditional on Displacement |
|-----------|
| <img width="962" height="466" alt="Screenshot 2025-08-27 at 3 52 07 PM" src="https://github.com/user-attachments/assets/11883978-8fa2-49e4-b1b8-9e5a58e88b5e" />  |

- The plot above are not pairwise comparisons but they can give us an idea of what they would be like. What we have are EMMs for the factor 'cyl' conditional on levels of displacement that we specified. Displacement is a continuous variable, so we used it to generate EMMs for cyl by modifying and extending it to function as a factor with three levels (100, 200, 300).

# Part 4: Comparisons and contrasts in emmeans
- The **most common follow up test with factors** is to calculate their estimated marginal means (EMMs) and then compare them to each other. The 'emmeans()' package basically does this, and there are different ways to write the code but the output is always going to be the same (ex: `pairs()` vs 'specs = pairwise~'. 
- As mentioned, there are a lot of arguments once can specify within `emmeans()`, `pairs()`, or within `summary()`. In many cases it does not matter at which step the arguments get specified. Common arguments to use would be 'infer', 'adjust', 'null', 'reverse', 'level'. 
- When you generate EMMs or the next step which is a table of pairwise comparisons, you can visualize your results by using the `plot()` function. When doing this it is also recommended to change the 'comparisons' argument to TRUE. 
- We can view the EMMs, pairwise comparison, and p-values within a matrix instead of separate tables using the `pwpm()` function, which can be useful when there are many levels within one or two factors.
- Within `pwpm()`, you can also run non-inferiority tests using the 'delta' argument- this is more for clinical trials so we will not cover that here.
- We can calculate **effect sizes** using `emmeans()` (not sure if this is helpful since there are other functions available to do this), using the `eff_size()` function, however you will need to specify the EMMs, the **standard error** of the model, which is very similar to the standard deviation of the residuals, and the error degrees of freedom to the F-statistic of the lm model (it's a bit of work and not very intuitive).
- A very power function that is explore here but not in depth (but it really should), is the `contrast()` function. This makes follow-up tests much more flexible, since we can do analyses outside of just pairwise comparisons. For example, we can specify the argument 'method' to 'pairwise' comparisons if that is what we want to do, but we can also specify it to consecutive contrasts ("consec"), effect coding ("eff"), dummy coding ("trt.vs.ctrl"), polynomial ("poly"), and much more. This is something that we should really follow up on in our own guide. 

```
# Specify the model
m1 <- lm(log(conc) ~ source + factor(percent), data = pigs)
EMM.source <- emmeans(m1, "source")
pairs(EMM.source, infer = TRUE, type = "response")

# Matrix display of the pairwise contrasts
pwpm(EMM.source, flip = TRUE)

# Effect size (Cohen's d) of pairwise comparison 
eff_size(EMM.source, sigma = sigma(m1), edf = 23) # edf = degrees of freedom from model

# Graphin the EMMS (red overlap means non-significant! default Tukey adjusted)
plot(EMM.source, comparisons = TRUE, xlab = "Estimated log(concentration)") + theme_classic()

# using a new plot approach with p-values associated with pairwise comparison
pwpp(EMM.source) + theme_classic()

# These graphs can get cluttered tho
m2 <- lm(log(conc) ~ source * factor(percent), data = pigs)
EMM.source.percent <- emmeans(m2,  ~ source + percent)
pwpp(EMM.source.percent, type = "response") + theme_classic()

# Visualize this by source to declutter - additionally now it is doing percent pairwise comparisons nested within source!
# Notice the p-values are now stronger!
pwpp(EMM.source.percent, by = "source", type = "response") + theme_classic()
```

# Part 5: Interaction Analysis in Emmeans

```
# Check the data
str(auto.noise)
xtabs(~ size + type + side, auto.noise)

# Quickly view the data
auto.noise %>%
  ggplot(aes(x = size, y = noise, color = type)) +
  facet_wrap(~side) +
  geom_jitter(width = .2, size = 3, alpha = .7) +
  theme_classic()

# Specify a model
noise.lm <- lm(noise/10 ~ size * type * side, data = auto.noise)
anova(noise.lm)
Anova(noise.lm, type = "III")

# This is bad (misleading results); however, technically this isn't always bad to do- but it is in this case
one.emms <- emmeans(noise.lm, pairwise ~ size)
plot(one.emms, xlab = "Estimated Noise/10") + theme_classic()

# Visualize the data using emmip() - this is estimated data not raw data
# What do we see? Medium is not always louder!
emmip(noise.lm, type ~ size | side, CIs = TRUE) + theme_classic()

# Calculating emmeans for the two-way interaction
two.emms <- emmeans(noise.lm, pairwise ~ size | type)
two.emms

# plot this
plot(two.emms, comparisons = TRUE) + theme_classic()
```

| Data Plot vs Model Plot (Visualizing the Interaction) |
|-------------------------------------------------------|
| <img width="1236" height="609" alt="Screenshot 2025-08-27 at 4 27 41 PM" src="https://github.com/user-attachments/assets/be4a5671-ea6a-497f-9a61-ce37c6dceb1f" /> |

- Above we can see the distinction between plotting the raw data vs what the model looks like. Both plots capture a pretty strong interaction between 'type' and 'size', where medium size cars that are Std type are much loud than those that are Octel, however, this loudness from Std is not really present in size S and L cars. 

```
# Simple contrasts
noise.emm <- emmeans(noise.lm, ~ size * side * type)
ref_grid(noise.lm)
ref_grid(noise.lm) @ grid

# These are equivalent
pairs(noise.emm, simple = "size")
pairs(noise.emm, by = c("side", "type"))

# Running simple contrasts - pairwise contrasts while removing one factor
contrast(noise.emm, "consec", simple = "each", combine = TRUE, adjust = "mvt")

# Running interaction contrasts (contrast of contrasts); Skipping section
contrast(two.emms[[1]], "poly")
IC_st <- contrast(two.emms[[1]], interaction = c("poly","consec"), by = NULL)
IC_st

# What contrast is being tested
coef(IC_st)

# Skipped some important stuff related to contrasts and interpreting them
# Ex: Testing Linear vs Quadratic Contrast As Main Effects and Interactions
```

| Three Factor EMMs Reference Grid | `contrast()` for simple consecutive pairwise comparisons | Consecutive Simple Pairwise Contrasts |
|--------------------------|--------|------------------------------------------|
| <img width="271" height="368" alt="Screenshot 2025-08-28 at 1 01 45 PM" src="https://github.com/user-attachments/assets/f0736ea3-b61a-46fb-acaa-089c210bd399" /> | <img width="790" height="517" alt="Screenshot 2025-08-28 at 1 12 21 PM" src="https://github.com/user-attachments/assets/1b73482c-ec10-411a-bcf6-7b2fe5b7063e" /> |<img width="639" height="462" alt="Screenshot 2025-08-28 at 1 02 18 PM" src="https://github.com/user-attachments/assets/78bf5ce0-4a89-4581-b8f2-9aa4bdf03b25" /> |

- Here is an example of how to analyze a three-way interaction with three factors. This is not absolute, there can be other courses that the analyst can take. First we start by printing out the reference grid for the model we specified. We see that there are three factors: size (three levels), type (two levels), and side (two levels), thus, there are 3 x 2 x 2 = 12 cell means that will be calculate, and those means will be used to generate the marginal means. Additionally we see that three observations for each level combination of size, type and size.
- In the middle table we use the `contrast()` function, which is a very important function within the 'emmeans' package that also takes in several arguments. What makes it unique is that we can use this extend our EMMs comparisons past pairwise. On the left side of the middle table we specified the 'simple' argument, which is not unique to `contrast()`, but what it does is organize the EMMs so that the ones that correspond to 'size' are conditional on the other two factors- aka EMMs are calculated for all level combinations of the other two factors. On the right side of the middle table we specified the argument 'method = "consec"', which basically creates **consecutive comparisons**. This only compares the EMMs of levels that are adjacent to each other- so we see in our output that there are no S-L comparisons. This is ideal if your factor is ordinal in some way and can help with power by not including calculations for comparisons we don't care for. 
- The table to the right is the most comprehensive- here we do **simple consecutive comparisons** for all factors in the three-way interaction, adjust for multiple comparison using "mvt", and then combine the three list into one nice table. This is very useful to get the most information we need from a three-way interaction. 
- Additionally, there is more information that should be covered about the `contrast()` function and how it relates to polynomial and polynomial interaction contrasts, but we will be skipping that for now. 

```
fiber.lm <- lm(strength ~ diameter*machine, data = fiber)

# Create an aggregate dataset
fiber.agg <- fiber %>%
  group_by(machine) %>%
  summarise(mean_diameter = mean(diameter),
            mean_strength = mean(strength))

# View the data as descriptives
ggplot() +
  geom_point(data = fiber, aes(x = diameter, y = strength, color = machine)) +
  geom_point(data = fiber.agg, aes(x = mean_diameter, y = mean_strength, color = machine),
             size = 5, shape = 2) +
  geom_smooth(data = fiber, aes(x = diameter, y = strength, color = machine),
              method = "lm", se = F, linewidth = .5) +
  facet_wrap(~machine) +
  theme_classic()

# Compare slopes
emtrends(fiber.lm, pairwise~ machine, var = "diameter")

# Visualize the model estimated slopes (trends)
emmip(fiber.lm, machine ~ diameter, cov.reduce = range) + theme_classic()
```

| Visualizing the Data vs the Model  | Slope Contrasts (Not Simple Slopes) |
|------------------------------------|-------------------------------------|
| <img width="1091" height="535" alt="Screenshot 2025-08-28 at 5 39 54 PM" src="https://github.com/user-attachments/assets/9fb8c0b3-760e-46b3-bc06-53f35cb2b4d3" /> | <img width="574" height="312" alt="Screenshot 2025-08-28 at 5 45 48 PM" src="https://github.com/user-attachments/assets/7b01a0d9-f331-41f9-8e68-9650af17f443" /> |
- The plot on the left side is comparing the descriptive data information to that of the model. For the descriptive part, we generated slopes using OLS within `ggplot()`, additionally we plotted the means of each factor to also compare for the effect of machine rather than just look at slopes. For the model plot, it is just showing the slopes overlap each other, and not surprisingly they look to be very similar. 
- We can confirm they are similar by doing a pairwise comparisons of the slopes with a Tukey adjustment and see that there are no significant p-values.

```
# Specify three complicated models
org.quad <- lm(cbind(sales1, sales2) ~ poly(price1, price2, degree = 2) + day + store, data = oranges)
org.int <- lm(cbind(sales1, sales2) ~ price1 * price2 + day + store, data = oranges)
org.add <- lm(cbind(sales1, sales2) ~ price1 + price2 + day + store, data = oranges)

# Let's view these models (Creates a Plot for Each Outcome)
emmip(org.quad, price2 ~ price1 | variety, mult.name = "variety", cov.reduce = FALSE) + theme_classic()
emmip(org.int, price2 ~ price1 | variety, mult.name = "variety", cov.reduce = FALSE) + theme_classic()
emmip(org.add, price2 ~ price1 | variety, mult.name = "variety", cov.reduce = FALSE) + theme_classic()

# Which model to use?
nrow(coef(org.add)); nrow(coef(org.int)); nrow(coef(org.quad)); 
anova(org.add, org.int, org.quad) # it doesn't matter; we will use middle one

# Emtrends (price1 slopes)
emtrends(org.int, pairwise ~ variety, var = "price1", mult.name = "variety", infer = TRUE)
emtrends(org.int, pairwise ~ variety, var = "price1", mult.name = "variety", infer = TRUE,
         at = list(price2 = c(65))) # Increase price2 from mean changes results (weakens them)
emtrends(org.int, pairwise ~ variety, var = "price1", mult.name = "variety", infer = TRUE,
         at = list(price2 = c(33))) # Decreasimg price2 from mean changes results (strengthens them)

# Emtrends (price2 slopes; similar results as above)
emtrends(org.int, pairwise ~ variety, var = "price2", mult.name = "variety", infer = TRUE)
```

| Specifying Non-Linear Multivariate Models |
|-------------------------------------------|
| <img width="1390" height="581" alt="Screenshot 2025-08-28 at 5 50 33 PM" src="https://github.com/user-attachments/assets/2b7298d4-2d1f-46f8-b06d-579ed3b52f15" /> |

- Here we specified three different multivariate models. This can be done using the `lm()` function by having two vectors `cbind()` in the response variable part of the model. The models differ because in one the predictors price where modeled as polynomial (I think quadratic), in another there is an interaction specified between the two continuous covariates, and in the third model it is just main effects. Visually we can see how these different specifications produce different looking lines, where in the first we see the lines are allowed to curve, in the second we see the slope are allowed to differ, and in the third the slopes are the same but the intercepts are different. 
- The code here talks about how to interpret the results from a multivariate model- this can be further expanded upon later.

# Part 6: Transformations and link functions in emmeans
- When working with a transformed response variable, such as when you use `invert()`, `log()` or some other transformation within the call line of the model, that information about its transformation will be saved. For example, you will be able to see it in the call line of the model and when you run `emmeans()` on the model, the scale of the response variable will be presented at the bottom.
- This is very important because the math that is taking place, such as generating the estimated marginal means from the cell means of the factors in your model and the average of the covariates, is all being done in the transformed scale. Thus, the estimates that you see from the EMMs, their standard errors, and the 95% CI are all in this transformed scale.
- If we want to see this information back into the units of the response variable, we can use the argument 'type' and set it equal to "response". Now the output will represent EMMs, their standard errors, and the 95% CI in the original units of the response variable. However, it is very important to remember that regardless that math was still done in the transformed scale- therefore the linear relationship between the predictors and the outcome only applies in that scale and not that of the response! (I think!)
 - So basically, any t tests or p-values that you report all represent math done in the transformed scale, whether or not your back-transform the EMMs.

```
pigs.lm <- lm(log(conc) ~ source + factor(percent), data = pigs)

# Get the estimated marginal means
emm.src <- emmeans(pigs.lm, "source")
ref_grid(pigs.lm)
str(emm.src) # it's like ref_grid but for an emmGrid object

# Run summary on emmeans; almost like re-specifying what was coded for emmeans()
summary(emm.src, infer = TRUE, null = log(35)) # Basically comparing against a specified mean
summary(emm.src, infer = TRUE, null = log(35), type = "response") # Converts it back to 'conc' units
```

| EMMs Output In Transformed and Back-Transformed Table |
|-------------------------------------------------------|
| <img width="533" height="327" alt="Screenshot 2025-08-29 at 1 42 50 PM" src="https://github.com/user-attachments/assets/383a3070-a935-4b49-946c-214f22f4a29f" /> |

- Above are two tables showing the output of EMMs for the factor "source" that was specified in the 'pigs.lm' model. We see from the model specification that the outcome 'conc' was transformed into the natural log using the `log()` function. On the top table we see EMMs that range from 3.39-3.80, this is because they are in the natural log scale and that is reminded to us by the bottom output part that states 'Results are given on the log (not the response) scale.' The table below shows the EMMs in their original units of percentages (back transformed) and this is more obvious considering their range (29.8 - 44.6). Additionally we see the message 'Intervals are back-transformed from the log scale'. 
- The next important thing to notice is the 't.ratio' and the 'p.value', they are identical between tables. This is because the math itself is being done in the transformed scale and that information is left alone when EMMs are back transformed. 

```
# Explore neuralgia dataset
str(neuralgia)

# Generate contingency tables (see the interaction effect)
addmargins(xtabs(~ Pain + Treatment + Sex , neuralgia))
round(addmargins(prop.table(xtabs(~ Pain + Treatment + Sex , neuralgia), margin = 3)),2)

# Specify the model
neuralgia.glm <- glm(Pain ~ Treatment * Sex + Age, family = binomial(), data = neuralgia)
Anova(neuralgia.glm, type = "III")

# Obtain the EMMs
ref_grid(neuralgia.glm)
neuralgia.emm <- emmeans(neuralgia.glm, "Treatment", type = "response")
str(neuralgia.emm)
neuralgia.emm
pairs(neuralgia.emm, reverse = TRUE, infer = TRUE)

# Always plot the emms
plot(neuralgia.emm, comparisons = TRUE, xlab = "Estimated Pain (Probabilities)") + theme_classic()
```

| Back-Transformed Logit Pairwise Comparisons (OR) | Estimated Probabilities Plot |
|--------------------------------------------------|------------------------------|
| <img width="602" height="212" alt="Screenshot 2025-08-30 at 7 02 27 PM" src="https://github.com/user-attachments/assets/86cfeda7-0511-4c94-bd14-0c6fcbbce3a0" /> | <img width="470" height="429" alt="Screenshot 2025-08-30 at 7 02 57 PM" src="https://github.com/user-attachments/assets/0908f674-fd18-4694-a390-5584a87cae19" /> |

- The table to the left is the pairwise comparison of back transformed logits. Since it is not possible to subtract proportions from each other, instead we obtain an output of odds ratios (OR). Interestingly, the `pairs()` function for some reason produces OR regardless of whether the EMMs were specified as 'type = "response"', however specifying 'specs' to 'pairwise~' will produce logit differences. The table shows that by default Tukey method for multiple comparison was sone. Additionally, comparing the z.ratio and the p.value to a table of logit differences will be identical to that of the ORs because the math is done on the logit scale. 
- We can also plot the back transformed probabilities if we want to. 

```
# Address the interaction
neuralgia.emm2 <- emmeans(neuralgia.glm, ~ Treatment | Sex)

# Plot the interaction
plot(neuralgia.emm2, comparisons = TRUE)
emmip(neuralgia.emm2, Sex ~ Treatment) + theme_classic()

# Investigate the interaction with pairwise comparisons
pairs(neuralgia.emm2, infer = TRUE)
```

| Plotting the Estimated Cell Means of Two Factors To Investigate an Interaction |
|-------------------------------------------|
| <img width="1181" height="583" alt="Screenshot 2025-08-30 at 7 33 49 PM" src="https://github.com/user-attachments/assets/77a95e1b-14d6-4a8b-9a63-e6b543c597d3" /> |

- Above we are not plotting **estimated marginal means** because that only applies to when we plot the predicted means of one factor which happens to be calculated by averaging across the predicted means of the levels of another factor (whatever is specified in the original model). Instead we are plotting the predicted means for the level combinations of 'Sex' and 'Treatment' to visualize if there is an interaction effect. Instead, it looks like there is clear evidence for the main effects of Treatment and for Sex, but no interaction appears to be present. 
- Interestingly, there technically is an interaction taking place because while not very noticeable in the graph, in females there is no significant difference between treatment A and treatment P, but that difference is present in males. 

```
# Different ways to plot what we covered above (idk about scale approach)
neur.Tret.emm <- suppressMessages(emmeans(neuralgia.glm, "Treatment"))
plot(neur.Tret.emm, xlab = "Estimated Pain (Logit)", comparisons = TRUE) + theme_classic()
plot(neur.Tret.emm, type = "response", xlab = "Estimated Pain (Proportion)") + theme_classic()
plot(neur.Tret.emm, type = "scale", xlab = "Estimated Pain (Portion)- calculated in Logit Scale", comparisons = TRUE) + theme_classic()
plot(neur.Tret.emm, type = "scale", breaks = seq(0.10, 0.90, by = 0.10),
     minor_breaks = seq(0.05, 0.95, by = 0.05)) + theme_classic()

# Plotting but incorporating ggplot() functions
plot(neur.Tret.emm, type = "response") +
  ggplot2::scale_x_continuous(trans = scales::asn_trans(),
                              breaks = seq(0.10, 0.90, by = 0.10)) +
  theme_classic()
```


- More information on plotting but honestly I don't think it is that important. 

```
# Model having both a response transformation and a link function
warp.glm <- glm(sqrt(breaks) ~ wool*tension, family = Gamma(link = "inverse"), data = warpbreaks)
ref_grid(warp.glm)
ref_grid(warp.glm) @ grid

# Calculate predicted means in the transformed scale (sqrt() + inverse())
emmeans(warp.glm, ~ tension | wool)

# Calculated predicted means conditional on wool (undo both transformations)
emmeans(warp.glm, ~ tension | wool, type = "response")

# Calculate predicted means condition on wool (undo link transformation, still sqrt transformed)
emmeans(warp.glm, ~ tension | wool, type = "unlink")
```

| Transformation of Response Variable Across Factors With Link Transformation Included | Predicted Cell Means At Different Back Transformation States |
|-------|-------------|
| <img width="1097" height="503" alt="Screenshot 2025-08-30 at 10 28 02 PM" src="https://github.com/user-attachments/assets/782b51b0-e6cf-464b-b708-3f17ba12a142" /> | <img width="538" height="616" alt="Screenshot 2025-08-30 at 10 58 53 PM" src="https://github.com/user-attachments/assets/e56accab-4890-4e3b-b352-37b041c8ea7f" /> |

- In the plot to the left we see the response scale 'breaks' in its original units (10-70), when transformed with a square root (3.16-8.37), and when transformed with the inverse of the square root (0.119 - 0.312). We are showing this because the model we fit to the outcome 'breaks' from the warpbreaks dataset is a Gamma regression with an inverse link function and a `sqrt()` transformed response. Thus the math that will be taking place in the model will be on this transformed scale of both the response and the link function. 
- This becomes very apparent when we print out the estimated cell means for level combinations of tension and wool. On the top table (right side), we see that the means are ranging from 0.153 - 0.232, this is because the math is being done on the inverse scale with a square root response variable. In the middle table we have undone the link function and only the link function, which was the inverse, so the predicted means are the square root of the response. The last table shows the means when both the link function and the square root transformation are removed. As mentioned multiple times, all of the math is done on the square root transformed + link function inverse scale, therefore the t.ratios and p.values will be identical across the tables (not shown here).

```
# Standardized response
fiber.lm <- lm(scale(strength) ~ machine * scale(diameter), data = fiber)
emmeans(fiber.lm, "machine")   # on the standardized scale
emmeans(fiber.lm, "machine", type = "response")   # strength scale (undo the scale)

# Plotting the predicted means
emmip(fiber.lm, machine ~ diameter, cov.reduce = F, CIs = TRUE)
plot_model(fiber.lm, type = "pred", terms = c("diameter", "machine"))

# Now let's try emtrends
emtrends(fiber.lm, "machine", var = "diameter") # scale(machine)/diameter (partially standardized)
emtrends(fiber.lm, "machine", var = "diameter", regrid = "response") # removes all scaling (not standardized)
mean(fiber$diameter) ; sd(fiber$diameter)
emtrends(fiber.lm, "machine", var = "scale(diameter, 24.133, 4.323)") # scale(machine)/scale(diameter) - dumbbb
```

| 4 Plots Showing Regular Scale, Partially Standardized, and Fully Standardized OMMs |
|------------------------------------------------------------------------------------|
| <img width="1379" height="709" alt="Screenshot 2025-08-31 at 2 31 15 AM" src="https://github.com/user-attachments/assets/04a9f859-bad5-47b1-9b5b-0818dbf9b64e" /> |

- Above we have four plots that show the same information, just that in some plots one or both of the variables (diameter and strength) were standardized using the `scale()` function. It is important to mention that the `scale()` was used on the variables before grouping them by machine- had this step be missed then every standardized variable would have a mean of 0, which is not the case. 
- The coordinates are showing the OMM for each level of machine, which is similar but not the same as the EMMs that are generated from the model using the `emmeans()` function. The reasoning for standardizing the variables is to get an overall feeling of the effect size, which is a standardized measure of how strong an effect is, aka a standardized mean difference.

| Predicted Standardized Values of Strength |
|-------------------------------------------|
| <img width="975" height="567" alt="Screenshot 2025-08-31 at 3 47 37 AM" src="https://github.com/user-attachments/assets/ffe4d232-3b86-4979-9bf0-e8fec7240c4b" /> |

- These are the predicted means from the model using `emmip()` and `plot_model()`. An interesting thing to note is that (to the best of my knowledge) the outcome will remained standardized but the 'diameter' predictor will be back transformed into its original units for some reason. The perk of the `emmip()` plot is that it also informs us where there are values for the data (the horizontal rectangles) while the `plot_model` plot ignores that information and makes it appear like there is data across the whole range of 'diameter', which is not the case.

| Machine EMMs | Estimated Linear Trends |
|--------------|-------------------------|
| <img width="571" height="311" alt="Screenshot 2025-08-31 at 11 49 53 AM" src="https://github.com/user-attachments/assets/57bab410-c09e-4d57-83bc-64b292d9a8fa" /> | <img width="629" height="482" alt="Screenshot 2025-08-31 at 11 51 19 AM" src="https://github.com/user-attachments/assets/9da6b959-c415-4a63-b877-5e54011eb4a6" /> |

- When looking at the EMMs, it is mentioned that they may be misleading due to the interaction. This because 'scale(diameter)' is also included in the model. I don't think this is a bad thing at all and what we are seeing are literally adjusted means, which is very reasonable to report. On the top we see the results as effect sizes, due to both the predictor and outcome being standardized within the model. We can also use the 'type = "response' to essentially remove the scale transformation, which will return the EMMs into the original units. Notice how this information from the table closely matches the OMMs from the plots above. 
- In the second table we see the results from the estimated linear trends, so these are slopes- technically simple slopes. The results are incomplete, there really should be a p-value, which we could have obtained by including 'infer = TRUE'. Anyway, we are most interested in the beta coefficients themselves. For the table on the top, we can see the fully standardized beta coefficients, which represent the expected change of the outcome in standard units for every one standard unit increase in the predictor. Since the slopes (0.960, 0.745, 0.751) are fully standardized, then they are comparable to each other, meaning that the slope for A is the largest. However, without doing pairwise comparisons on these slopes we won't know for sure. To confirm that these are standardized we can compare them to the model output slopes at the very bottom of the table (0.960, 0.960 - 0.215, 0.960 - 0.209). Also, as we can see from the code in `emtrends()`, simply using `scale()` on diameter is not enough, you also need to include its mean (24.133) and standard deviation (4.323) to get it to work. The middle table, when the `scale()` does not get specified shows you a partial standardized output and lastly to have it in the original units we can specify 'regrid = "response"'. 

