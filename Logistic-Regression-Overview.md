# Overview

This wiki page will be detailing important information about logistic regression from several sources. The aim is to identify when to use logistic regression, what are the advantages and disadvantages, and how to interpret the model outputs from logistic regression. Also, for more information on probability, odds, log-odds and the interpretation of logistic regression, please review [FAQ: How Do I Interpret Odds Ratios in Logistic Regression](https://stats.oarc.ucla.edu/other/mult-pkg/faq/general/faq-how-do-i-interpret-odds-ratios-in-logistic-regression/)

## Background

The background was heavily inspired by [Logistic Regression Advanced Statistics Using R](https://advstats.psychstat.org/book/logistic/index.php)

It is important to note what the goal of using logistic regression is and what the notation looks like. Here we are trying to predict a dichotomous outcome variable (0,1) from a set of predictors. The problem occurs because the values of our predictors are going to vary- as they should, but our outcome does not. So to get around this, logistic regression models the **probability** of an event occurring, specifically *p*=1. 

There is another problem, probabilities are restricted from 0 to 1 and just like before, we want our outcome variable to vary more. To get around this, we can use the log of the odds, which is the same as taking the logs of a probability occurring divided by the probability not occurring (odds).

$$\eta = log(\frac{p}{1-p}) $$

By calculating the log of the odds, the distribution of the modeled probabilities changes to -$`\infty`$ when *P*=0 and $`\infty`$ when *P*=1. Thus, to further drive the point home, we model the outcome of a dichotomous variable using the logit of the probability of the event occurring. The logit is the natural logarithm of the odds of the event occurring, specifically the event being equal to 1.

$$logit(p_{i}) = log(\frac{p_{i}}{1-p_{i}}) = \eta_{i} = \beta_{0} + \beta_{1}x_{1i} +...+ \beta_{k}x_{ki}$$

## Interpreting the Results

Let's say we run an empty logistic regression model, the y-intercept for that model will be the log odds of the probability of the outcome equaling 1. In other words, if you obtain the number of times the event is equal to 1 in the raw data and divide it by the total number of observations, that value will be equal to the y intercept (log odds of the event = 1) when converted back into a probability (`plogis()`).

$$\beta_{0} = log(\frac{p}{1-p})$$

Now let's say you run a logistic regression with a predictor. The y-intercept will no longer represent the log odds of the probability of the event = 1 in the data, instead, the y-intercept will express some probability of the event when the included predictor into the model is at 0! What becomes meaningful now is the interpretation of the beta coefficients. These beta estimates represent the **difference in log odds when a predictor changes by 1 unit**. Meaning that these beta estimates are always giving you information about a comparison, **not** to the y-intercept like in regression with factors, but more like a difference when looking at the effect of a continuous variable. For example, if a predictor is treatment group (0, 1), then the beta estimate will represent the log odds of the treatment (treatment is equal to 1) influencing the probability of the outcome event being equal to 1. Thus, taking the exponential `exp()` of this estimate will convert it into an `odds ratio`, which is what gets interpreted- with a value greater than 1 meaning it increases the probability of the outcome being equal to 1, a value smaller than 1 decreases the probability of the outcome being equal to 1, and a value near 1 indicates there is not much of a difference in the effect of the group on the probability of the outcome being equal to 1. 

We notate this as well with the following two expressions, both sides of the same coin.

- When the predictor $`x_{1}`$ is equal to 1

$$log(\frac{p}{1-p})|(x_{1}=1) = \beta_{0} + \beta_{1}$$

- When the predictor $`x_{1}`$ is equal to 0

$$log(\frac{p}{1-p})|(x_{1}=0) = \beta_{0} + \beta_{1}$$

- The beta estimate for this predictor $`x_{1}`$ is expressed as a difference between its two levels. 

$$log(\frac{p}{1-p})|(x_{1}=1)-log(\frac{p}{1-p})|(x_{1}=0)$$

- When subtracting log odds, we can essentially rewrite the expression as division, due to the rules at this unit scale. The expression below is pretty ugly but essentially it is the odds of $`x_{1}=1`$ divided by the odds of $`x_{1}=0`$ inside of the natural log. Also do not get it confused, these values of 0's and 1's represent the values of the predictor not the outcome!

$$log(\frac{\frac{p(x_{i}=1)}{1-p(x_{i}=1)}}{\frac{p(x_{i}=0)}{1-p(x_{i}=0)}}) = \beta_{1}$$

- Thus, really the next step is to remove the natural log portion of the equation above, we can do that by using the `exp()` function. This leaves us with the following:

$$\frac{ODDS(x_{1}=1)}{ODDS(x_{1}=0)} = exp(\beta_{1})$$

- As mentioned, the exponential of the beta estimates (not including the y-intercept) will represent an odds ratio, which is what gets interpreted from the model. This value when greater than 1 can be interpreted as times. Thus, if a beta estimate produces an odds ratio of 2, then that means when the **predictor is equal to 1** that the odds of the outcome being equal to 1 is two times the odds of the outcome being equal to 0.

- The odds ratio can also be explained by percentages instead of times (notice the explanation will always state odds not matter what). Take the calculated odds ratio and subtract it by 1. The value that remains is the percentage of increase in the odds of the outcome being equal to 1 than the outcome being equal to 0 when the predictor is equal to 1. 

- Now, if the odds ratio calculated from the beta estimate is less than 1, then we can use the method from above to better explain its effect. Take that value and subtract it by 1 and then change its sign to positive. That value will now represent the percentage decrease in the odds of the outcome being equal to 1 compared to the outcome being equal to 0 when the predictor is equal to 1.

## Standard Errors and Confidence Intervals
 
We producing a beta estimate, the test for inferential statistics is going to be a z-test, not a t-test. Additionally, some statistical programs will produce a Wald statistics. The Wald statistic is just the square of the z-test, therefore, they are both providing the same information. Obviously if the p-value corresponding with the z-test is smaller than the alpha threshold then that would be considered a significant predictor. 

Additionally, it is common to report not the standard errors of the log odds (which gets converted into an odds ratio) but the confidence intervals! To obtain the confidence intervals, we can use the `confint()` function. Now you have to be cautious! If you simply use the `confint()` function on your model, you will obtain the confidence intervals of the log odds. We do not want to report that (unless you will be reporting your findings in the log odds scale), instead, you will want to exponentiate these values- so it is advised to use `exp(confint(model))`. If the values within the range of your confidence interval DO NOT CROSS the value 1, then that means that predictor is significant. 

## Overall Model Fit

In a multiple regression, our interest is to assess model fit by seeing how much of the variance in the outcome is explained by the introduction of predictors. For logistic regression, we cannot calculate this variance- instead we are focused on **deviance**! An empty model is used to describe how much deviance is present when the overall mean probability is used as a predictor. When we add predictors to the model, we expect the deviance to decrease. If the deviance is statistically significant from that of the empty model, then we will know the predictors in that model as significant and overall useful. Additionally, it is important to note that the difference in the deviance follows as **chi-square distribution**. Essentially we can test this in model comparison using the `anova()` function. 

# Example 1: 

The following information is following the example from [Logistic Regression Advanced Statistics Using R](https://advstats.psychstat.org/book/logistic/index.php), where we will be predicting compliance with mammography screening recommendations (1: yes; 2: No).

This dataset requires no cleaning, which is nice so we can get directly to the point.

```
# Load in data
mamm <- read.csv("https://advstats.psychstat.org/data/mamm.csv")
```

|Descriptive of the Dataset|
|--------------------------|
|<img width="383" alt="Screenshot 2024-12-27 at 3 34 42 AM" src="https://github.com/user-attachments/assets/e659298b-0cc0-4854-bd57-e1c2a761d5d2" />|

Where:
 - y: compliance with mammography screening recommendations (1; 0)
 - x1: whether she physician recommendation for screener (1; 0)
 - x2: current patient knowledge of screening and breast cancer (.11-.89)
 - x3: patient perception of screening benefits (0; 1; 2; 3; 4; 5)
 - x4: patient perception of barriers/issues with being screened (0; 1; 2; 3; 4; 5)

Now we can run a model with all of the predictors in it. To run a logistic regression, we neeed to use the generalized linear model function `glm()` and we need to specify the family `family = binomial` and the link function `(link='logit')`. The family parameter indicates what distribution to be used for the outcome- for logistic regression we will be using 
```
m1<-glm(y~x1+x2+x3+x4, family=binomial(link='logit'), data=mamm)
summary(m1)
```
| Model Output |
|--------------|
|<img width="527" alt="Screenshot 2024-12-27 at 3 39 29 AM" src="https://github.com/user-attachments/assets/1c8eec63-bf3c-44cd-8d18-35988c861b69" />|

As we should know from the background section, the estimates provided are all log odds, to make sense of these values we will need to exponentiate them using `exp()`.

|Model Odds Ratios/Odds Percentages|
|-----------------|
| <img width="441" alt="Screenshot 2024-12-27 at 3 49 52 AM" src="https://github.com/user-attachments/assets/6f0e7453-9ee6-45de-be0f-a428ed6a7919" /> |

Now there are two approached to interpreting the results, by keeping them in their original exponentiated format and reporting the values as times of odds or we can subtract them by one, changing the interpretation to percentage change in the odds. 
- 'For x1, if a woman receives a screening recommendation, the odds for her to be in compliance with screening is about 5.9 times of the odds of a woman who does not receive a recommendation given x2, x3, and x4 are the same.'
- 'For x2, if a woman has one unit more knowledge on breast cancer and mammography screening, the odds for her to be in compliance with screening decreases 58.1% (.419-1 = -58.1%, negative number means decrease), keeping other variables constant.'
- 'For x3, if a woman's perception about the benefit increases one unit, the odds for her to be in compliance with screening increases 81% (1.81-1= 81%, positive number means increase), keeping other variables constant.'
- 'For x4, if a woman's perception about the barriers increases one unit, the odds for her to be in compliance with screening decreases 14.2% (.858-1 = -14.2%, negative number means decrease), keeping other variables constant.'

|Exponentiated Confidence Intervals| P-values in the Summary Output |
|----------------------------------|--------------------------------|
|<img width="293" alt="Screenshot 2024-12-27 at 4 03 54 AM" src="https://github.com/user-attachments/assets/b35913f0-efd4-4953-a910-90f66de2c32c" />| <img width="465" alt="Screenshot 2024-12-27 at 4 06 32 AM" src="https://github.com/user-attachments/assets/edd9017d-eea4-4ff6-bbed-75fb7c6de11e" />v|

The p-values from the `summary()` function and the exponentiated confidence intervals of the log-odds mention the same information- that x1 and x3 are significant predictors while x2 and x4 are not. 

# Example 2:

The following example is from [Logit Regression | R Data Analysis Examples](https://stats.oarc.ucla.edu/r/dae/logit-regression/).

```
# Load in the data
library(aod)
mydata <- read.csv("https://stats.idre.ucla.edu/stat/data/binary.csv")
```

We can use the following functions to better understand our data. We can also just use `describe()` from the psych package. A great function to use more frequently is `xtabs()` since it can create contingency tables across multiple variables.

|Descriptive of the Dataset|
|--------------------|
|<img width="490" alt="Screenshot 2024-12-27 at 12 48 42 PM" src="https://github.com/user-attachments/assets/9054977b-91b1-401b-a368-b1c10719d2b2" />|

Where:
 - gre: the score on their GRE test (continuous)
 - gpa: the grade point average (GPA) in high school (continuous)
 - rank: the prestige of the high school attended to- with 1 being the most prestige (1, 2, 3, 4).
 - admit: indicates if the applicant was admitted to the school or not (0,1)

Now lets run a model with all the predictors included. We quickly convert the variable rank into a factor. I also changed the reference to the lowest prestige school (this deviates from the example). 

```
mydata$rank <- factor(mydata$rank)
mylogit <- glm(admit ~ gre + gpa + rank, data = mydata, family = "binomial")
```

| Model Output |
|--------------|
| <img width="490" alt="Screenshot 2024-12-27 at 1 08 10 PM" src="https://github.com/user-attachments/assets/0e3e1282-7b95-49f0-a00a-413f293d21b9" /> |

The authors interpret the results while in log odds units. 
- For every one unit change in **gre**, the log odds of admission (versus non-admission) increases by **0.002**.
- For a one unit increase in **gpa**, the log odds of being admitted to graduate school increases by **0.804**.
- The indicator variables for **rank** have a slightly different interpretation. For example, having attended an undergraduate institution with **rank** of 4, versus an institution with a **rank** of 1, changes in the log odds of admission by **1.551**.

The next thing is to do omnibus test on the factor **rank** using **wald.test()** which is available in the **aod** library. I typically use the `Anova(model, type = "III")`, however maybe this approach is more accurate because it takes in the following outputs for it to work:
 - b: the coefficients of the model
 - Sigma: the variance and covariance matrix of the error terms
 - Terms: the position of the factor levels are in the matrix

After asking ChatGPT, I think I would rather stick with `Anova(model, type = "III)` since it is simpler, to the point, and provides the 'straightforward omnibus test for a factor'.
```
wald.test(b = coef(mylogit), Sigma = vcov(mylogit), Terms = 4:6)
``` 
|Omnibus Test Output Comparison|
|------------------------------|
| <img width="483" alt="Screenshot 2024-12-27 at 1 21 04 PM" src="https://github.com/user-attachments/assets/3bc02d85-58cb-47ea-a9a0-1360413af038" /> |

Now then, we can go a step forward by calculating our odds ratios and confidence intervals instead of settling with the log odds from the output.

```
# Display the odds ratios and the 95% CI for the betas
exp(cbind(OR = coef(mylogit), confint(mylogit)))
```

| Odds Ratios and 95% CI |
|------------------------|
|<img width="389" alt="Screenshot 2024-12-27 at 1 25 53 PM" src="https://github.com/user-attachments/assets/1378bec2-f8c0-46ce-ae77-31af212993a7" />|

This next section is an introduction to predicting probabilities of outcome success at different levels of the predictors. This is great for graphing findings, especially if you have a continuous and categorical predictor, because then you can plot how to probability of success changes (y-axis) across the values of the continuous predictor (x-axis) for different levels of the category (each has their own line). 

For simplicity, we can use the `predict()` function to obtain predicted probabilities of **rank** while controlling for **gpa** and **gre** scores. We will need to find a fixed value for both **gpa** and **gre** to do this, it makes the most sense to pick their means so that is what we will do. Below we create a new dataset containing their means, each in their own column, and have rows that vary by **rank**. We then feed this new dataset into `predict()` and include the name of our model plus the scale we want the predicted values in. By choosing `type="response"`, the predicted values will be probabilities and not log-odds.

```
newdata1 <- with(mydata, data.frame(gre = mean(gre), gpa = mean(gpa), rank = factor(1:4)))
newdata1$rankP <- predict(mylogit, newdata = newdata1, type = "response")
newdata1
```

| Predicted Values of Rank While Holding GRE and GPA Constant|
|------------------------------------------------------------|
| <img width="271" alt="Screenshot 2024-12-27 at 2 54 23 PM" src="https://github.com/user-attachments/assets/cf6c9421-d7b8-498f-8894-fc780a0c2b8c" /> |

We can interpret the information from above as the following. When hypothetically comparing applicants who are average in their GRE scores and average in their GPAs, we can see that those who went to the most prestigious schools (rank 1) have a much higher **predicted probability** (p=0.52) of getting admitted (outcome = 1) than those who went to the lest prestigious schools (rank4; p=.18).

Now that we understand how `predict()` works, that it needs a) a model, b) data with values of the predictors from the model, c) the scale units of the predicted values, we can use this knowledge to predict the probability of getting admitted (outcome = 1) at the full range of a continuous variable and school ranking. 

```
newdata2 <- with(mydata, data.frame(gre = rep(seq(from = 200, to = 800, length.out = 100), 4), 
                                    gpa = mean(gpa), 
                                    rank = factor(rep(1:4, each = 100))))

# Use predict this time to predict the log odds and their corresponding log odds SE
newdata3 <- cbind(newdata2, predict(mylogit, newdata = newdata2, type = "link", se = TRUE))

# Now do the calculations to obtain 95% CI in the log odds scale unit, AND THEN convert to probabilities
newdata3 <- within(newdata3, {
  PredictedProb <- plogis(fit)
  LL <- plogis(fit - (1.96 * se.fit))
  UL <- plogis(fit + (1.96 * se.fit))
})
```

The code from above is doing the following:
 - Creating a new dataset with 100 observations for **gre**, ranging sequentially from 200 (lowest possible value) to 800 (largest possible value) repeated 4 times so that this range is available for all four levels of factor. The mean of gpa is also included but it remains constant.
 - The log-odds are predicted from this dataset along with the standard error. It is kept in this unit scale `type= "link"`, because this is the scale we can do algebra with- meaning we can add/subtract 1.96 * standard errors to create log-odds 95% CI.
- After calculating the log-odds and their upper and lower limits, using the `plogis()` function to convert them into probabilities. 

Now we can use `ggplot()` to plot these predicted probabilities!

```
newdata3 %>% 
  ggplot(aes(x = gre, y = PredictedProb)) + 
  geom_line(aes(colour = rank), size = 1) +
  geom_ribbon(aes(ymin = LL, ymax = UL, fill = rank), alpha = 0.2) +
  theme_classic()
```

| Predicted Probabilities of Being Admitted Based on HS Rank and GRE scores at the mean of GPA|
|---------------------------------------------------------------------------------------------|
|  <img width="750" alt="Screenshot 2024-12-27 at 3 07 27 PM" src="https://github.com/user-attachments/assets/a07d848c-3725-4fab-80f8-3ce2ee2bc187" /> |

Looking at the graph above, we can see that as **gre** scores increase, the predicted probability of getting admitted also increases. Additionally, the ranking of the high school also affects the predicted probability of being accepted, with higher ranking schools leading to a higher probability of being accepted.


# Example 3:

The next example is from the titanic dataset, a commonly used dataset for logistic regression and machine learning. I chose this specific example from [Estimating a Logistic Regression Model in R](https://einsteinmed.edu/uploadedfiles/centers/ictr/new/estimating-a-logistic-regression-model-using-r.pdf?version=1.2) since it does not include the machine learning part. Additionally we will be adding more information from analyses done using this dataset in [Logistic Regression by Alwin Tan](https://rpubs.com/zheshuen/596809)

First, I was able to download the data from GitHub since someone nice had it saved there. We need to include the argument `stringsAsFactors = TRUE` when reading in the data or else it will be done improperly and crash. 

```
titanic <- read.csv("https://raw.githubusercontent.com/datasciencedojo/datasets/master/titanic.csv", 
                    stringsAsFactors = TRUE)

```

Next lets get some descriptions about our data and define what the variables mean. There are many variables in this dataset, most of which we will not be analyzing. Thus, we will keeping information from the variables:
 - Survived
 - Pclass
 - Sex
 - Age

Let's start by doing some data cleaning
```
# Select variables of interest
titanic_vars <- select(titanic, Survived, Pclass, Sex, Age)
titanic_vars <- filter(titanic_vars, complete.cases(titanic_vars))
```

Now we can get some descriptions of our variables

```
summary(titanic_vars)
describeBy(titanic_vars$Survived, titanic_vars$Pclass)
xtabs(~Survived + Sex + Pclass, data = titanic_vars)
```
| Titanic Variable Descriptives| Group Membership Frequencies Within Factor Levels |
|------------------------------|---------------------------------------------------|
|<img width="544" alt="Screenshot 2024-12-27 at 3 48 31 PM" src="https://github.com/user-attachments/assets/47223815-7c8d-437a-97d1-319396ee67de" /> |  <img width="407" alt="Screenshot 2024-12-27 at 3 49 57 PM" src="https://github.com/user-attachments/assets/ea10b2dc-6d59-410e-857b-2f346fc52917" /> |


Now we can run our logistic regression model

```
model <- glm(Survived~Pclass + Sex + Age, family="binomial",
             data=titanic_vars)
summary(model)
```

| Model Output|
|-------------|
| <img width="488" alt="Screenshot 2024-12-27 at 3 57 57 PM" src="https://github.com/user-attachments/assets/730eca3c-c292-4ba9-a7e5-b16fb1434a4a" /> | 
 
We can start interpret the log-odds in this output, or convert them into odds ratios and interpret that instead- I think that is the better approach and that is what the author did here.

```
# Print out the odd ratios and the confidence intervals
exp(cbind(OR = coef(model), confint(model)))
```

| Odds Ratios and 95% CI |
|------------------------|
|<img width="363" alt="Screenshot 2024-12-27 at 4 00 43 PM" src="https://github.com/user-attachments/assets/c5a3ce99-7cfc-411e-b065-5ff5910aa2b4" /> |

- 'Male passengers had a much lower odds of surviving the Titanic (OR=0.065, 95% CI:(0.052,0.108)). THe odds of survival is about 8% that of the odds of survival for female passangers'
- 'As passenger class increases by one unit (1st to 2nd or 2nd to 3rd), the odds of surviving decreased (OR=0.29, 05% CI: (0.23, 0.37)). Someone in 3rd class has about one third the odds of surviving compared to someone in 2nd class.'
- 'As age increases, the odds of surviving also decreases. So it appears that the idea of **women and children first** holds true in the Titanic disaster'.

The information from this example ends here. Next we will use what we learned from **Example 2** to create plots of predicted values showing the probability of survival for males and females at different classes and ages.

First we will start by creating a new dataset that contains the age range 1-80 for each sex (male, female) and Pclass (1, 2, 3) group combination. Then we should do a quality control to ensure the sample size for each group was calculated correctly. 

```
# Calculating probability predictions to graph the relationship of the three variables in the model
newdata1 <- with(titanic_vars, data.frame(Age = rep(seq(from =1, to = 80, length.out = 80),6),
                                          Sex = factor(rep(c("male", "female"), each = 240)),
                                          Pclass = factor(rep(rep(1:3, each = 80), 2))))

newdata1$QS <- paste0(newdata1$Sex, newdata1$Pclass)
table(newdata1$QS)
```

Next, we will predict the log odds and the standard errors using the model we created from this dataset.

```
# Now with this new dataset, predict the log-odds of survival and include their standard errors
newdata2 <- cbind(newdata1, predict(model, newdata = newdata1, response = "link", se = TRUE))

# Calculate the 95% CI and then convert the log odds plus the upper and lower limits into odd ratios
newdata2 <- within(newdata2, {
  PredictedProb <- plogis(fit)
  LL <- plogis(fit - (1.96 * se.fit))
  UL <- plogis(fit + (1.96 * se.fit))
})
```

Lastly, we can use similar code from **Example 2** to create the plots, this time we `facet_wrap` by Sex.

```
newdata2 %>% 
  ggplot(aes(x = Age, y = PredictedProb)) + 
  geom_line(aes(colour = Pclass), size = 1) +
  geom_ribbon(aes(ymin = LL, ymax = UL, fill = Pclass), alpha = 0.2) +
  facet_wrap(~Sex) +
  theme_classic()
```

| Predicted Probabilities of Survival By Sex, Age, and Class|
|-----------------------------------------------------------|
| <img width="697" alt="Screenshot 2024-12-27 at 4 38 16 PM" src="https://github.com/user-attachments/assets/65a2052f-934b-4bfb-9f14-1e3cf39c23a7" />  |


I don't think the next graphs are as useful, because they are essentially saying more or less the same story as the graph above but without the addition of age- however, this may be good to know in the future of graphs like there are required. Here is the code to create them, first we need to introduce the fitted values from the model back into the dataset and use `plogis()` to convert them from log odds into probabilities.

```
titanic_vars$Predicted.Prob <- plogis(model$fitted.values)
```

Next we can create the three plots of interest. The first is the sigmoid curve for the prediction overall from the model. The second is the prediction of survived probability by class and the third by sex. What creates the sigmoid lines is the `stat_smooth()` function, which just requires the parameters of the model, meaning the model type `method = "glm"` and information on its distribution `method.args = list(family= "binomial)"`. For plots that include multiple sigmoid lines, representing the levels of a factor, we need to add `fullrange = TRUE` as well.

```
titanic_vars %>%
  ggplot(aes(x = Predicted.Prob, y = Survived)) +
  geom_point() +
  stat_smooth(method = "glm", method.args = list(family = "binomial"), 
              se = FALSE, color = "black") +
  theme_classic()

titanic_vars %>%
  ggplot(aes(x = Predicted.Prob, y = Survived, color = factor(Pclass))) +
  geom_point(alpha=0.8,shape=1,stroke=1) +
  stat_smooth(method = "glm", method.args = list(family = "binomial"), 
              se = FALSE, fullrange = TRUE) +
  theme_classic()

titanic_vars %>%
  ggplot(aes(x = Predicted.Prob, y = Survived, color = factor(Sex))) +
  geom_point(alpha=0.8,shape=1,stroke=1) +
  stat_smooth(method = "glm", method.args = list(family = "binomial"), 
              se = FALSE, fullrange = TRUE) +
  theme_classic()
```
|  Overall Survival  | Survival by Pclass  | Survival by Gender  |
|-----|------|------|
| <img width="626" alt="Screenshot 2024-12-27 at 4 57 58 PM" src="https://github.com/user-attachments/assets/5d56d83a-8108-4284-aef2-070b9342bdf7" /> | <img width="626" alt="Screenshot 2024-12-27 at 4 58 13 PM" src="https://github.com/user-attachments/assets/930c71fa-fb5f-4c62-b107-931b239beacb" /> | <img width="626" alt="Screenshot 2024-12-27 at 4 58 31 PM" src="https://github.com/user-attachments/assets/52b75b56-dfab-49f6-bc06-062af99d9d01" /> |


# Example 4:

This example is the most comprehensive by far and greatly builds on the information obtain in the previous examples. The following information is from [Binary Logistic Regression in R By Antoine Soetewey](https://statsandr.com/blog/binary-logistic-regression-in-r/) 

First we will start by cleaning the data, which requires a few lines of code

```
# load in the data
library(kmed)
dat <- heart

# Clean the data
dat <- select(dat, 
              age, 
              sex, 
              chest_pain = cp,
              max_heartrate = thalach,
              heart_disease = class)

# Recode variables
dat$sex <- factor(dat$sex, levels = c(FALSE, TRUE), labels = c("female", "male"))
dat$chest_pain <- factor(dat$chest_pain, 
                         levels = 1:4, 
                         labels = c("typical angina", "atypical angina", "non-anginal pain", "asymptomatic"))
dat$heart_disease <- ifelse(dat$heart_disease == 0, 0, 1)
dat$heart_disease <- factor(dat$heart_disease, levels = c(0,1), labels = c("no disease", "disease"))
```

Next lets get some descriptions of the variables in our dataset

```
summary(dat)
do.call(rbind, describeBy(as.numeric(dat$heart_disease), dat$sex))
do.call(rbind, describeBy(as.numeric(dat$heart_disease), dat$chest_pain))
xtabs(~heart_disease + sex + chest_pain, data= dat)
```

| Descriptives of the Dataset  | Frequency of Group Membership |
|------------------------------|-------------------------------|
| <img width="668" alt="Screenshot 2024-12-27 at 6 18 43 PM" src="https://github.com/user-attachments/assets/8886294b-b340-4653-a30d-610457bc9ede" /> |  <img width="406" alt="Screenshot 2024-12-27 at 6 19 14 PM" src="https://github.com/user-attachments/assets/c518cd24-79d7-4754-83e3-dc4f284b4046" /> |

Now we can fit two models. We will fit two univariate models.

```
m1 <- glm(heart_disease ~ age, data = dat,
          family = "binomial")
m2 <- glm(heart_disease ~ sex, data = dat,
          family = "binomial")
```

We can then graph the output of model- keep in mind we don't really need to do this since what we are really after is the odd ratios of the beta estimates along with their 95% CI that indicates significance. 

| Output of Age Predicting Heart Disease  | Output of Sex Predicting Heart Disease |
|-----------------------------------------|----------------------------------------|
| <img width="503" alt="Screenshot 2024-12-27 at 6 22 45 PM" src="https://github.com/user-attachments/assets/53f2cfa6-4298-4bb0-b3ca-9f71f5a5e4f0" /> | <img width="503" alt="Screenshot 2024-12-27 at 6 23 10 PM" src="https://github.com/user-attachments/assets/3a081962-2d90-4147-845f-20170d315132" /> |

Now we can do the following. First let's obtain the odds ratio and the 95% CI. Additionally, lets convert the y-intercept from a log odds into a proportion.

```
round(exp(cbind(coef(m1), confint(m1))),3)
round(plogis(coef(m1)[1]),3)

round(exp(cbind(coef(m2), confint(m2))),3)
round(plogis(coef(m2)[1]),3)
```
| Odd Ratios and 95% CI (Age) | Odd Ratios and 95% CI (Sex)|
|-----------------------------------------|----------------------------------------|
<img width="341" alt="Screenshot 2024-12-27 at 6 27 43 PM" src="https://github.com/user-attachments/assets/3012647f-52aa-42da-8472-ae5c100b4843" /> |<img width="341" alt="Screenshot 2024-12-27 at 6 28 29 PM" src="https://github.com/user-attachments/assets/8c2a250e-4c8a-4457-a5b2-8f4cb627fc65" /> |

- What is interesting here is that the y-intercept is technically interpretable in these models. For example, the y-intercept of age means that a child at the age of 0 will have a 4.5% chance of developing heart disease in the age model. Additionally, females have a 26% chance of having heart disease. 
- The odds ratios still cary the same interpretation that we should know well by now. That for one unit increase in age, there is a 5.4% chance of getting heart disease in the age model. The sex model indicates the odds of having heart disease in males is 3.57 times the odds of females developing heart disease. 

Lastly, we will now be introduced into the `plot_model()` function from the 'sjPlot' package. This function creates the same plots that we coded for in **Example 2** and **Example 3**. It does this by plotting the predicted probability of getting heart disease from predictors in the model

```
library(sjPlot)
plot_model(m1, type= "pred", terms = "age") +
  labs(y = "Prob(heart disease)") +
  theme_classic()

plot_model(m2, type= "pred", terms = "sex") +
  labs(y = "Prob(heart disease)") +
  theme_classic()
```

| Predicted Probability of Heart Disease by Age   | Predicted Probability of Heart Disease by Sex  |
|-------------------------------------------------|------------------------------------------------|
| <img width="620" alt="Screenshot 2024-12-27 at 6 34 50 PM" src="https://github.com/user-attachments/assets/d80be263-0456-4d8d-99e0-0f1b69e295c6" /> |  <img width="620" alt="Screenshot 2024-12-27 at 6 35 09 PM" src="https://github.com/user-attachments/assets/75ada23d-add1-4c4b-802b-048cb6de7251" /> |

#### Is plot_model doing what we think it is doing?

- Yes, I used `plot_model()` on the models from **Exercise 2** and **Exercise 3** to obtain the same plots.

```
# Plot from Exercise 2
plot_model(mylogit, type= "pred", terms = c("gre","rank")) +
  labs(y = "PredictedPer") +
  theme_classic()

# plot from Exercise 3
plot_model(model, type= "pred", terms = c("Age","Pclass", "Sex")) +
  labs(y = "Prob(heart disease)") +
  theme_classic()
```

| Plotting Predicted Percentages from Exercise 2| Plotting Predicted Percentages from Exercise 3|
|------------------|--------------------|
| <img width="513" alt="Screenshot 2024-12-27 at 8 31 34 PM" src="https://github.com/user-attachments/assets/fa353ae1-0c8a-4d85-aaa1-5578247bab88" /> |    <img width="513" alt="Screenshot 2024-12-27 at 8 32 01 PM" src="https://github.com/user-attachments/assets/8f540167-3dcf-43d7-aab1-dda184658d36" /> |


Now let's start by fitting a model with all of the predictors.

```
m3 <- glm(heart_disease~., data = dat,
          family = "binomial")
Anova(m3, type = "III")
summary(m3)
exp(cbind(coef(m3), confint(m3)))
```

| Omnibus Test | Model Output |  Odds Ratio and 95% CI   |
|--------------|--------------|--------------------------|
| <img width="461" alt="Screenshot 2024-12-27 at 6 59 56 PM" src="https://github.com/user-attachments/assets/672b507a-124d-411d-92cb-31ff6c896422" />| <img width="565" alt="Screenshot 2024-12-27 at 7 01 06 PM" src="https://github.com/user-attachments/assets/6d3407bb-6f61-496d-aa83-a2015574a629" /> |  <img width="449" alt="Screenshot 2024-12-27 at 7 01 34 PM" src="https://github.com/user-attachments/assets/5a37c934-06b3-479e-921b-a0b8abbf0063" /> |

From the 'Odds Ratio and 95% CI' table, we can conclude that
- 'Age: the odds of having a heart disease are multiple by a factor of 1.04 for each one-unit increase in age, all else being equal'
- 'Sex: the odds of developing a heart disease for males are 5.4 times the odds for females, all else being equal.'
- 'Chest pain: the odds of developing a heart diseas for people suffering from chest pain on the type "asymptomatic" are 7.13 times the odds for people suffering from chest pain of the type "typical angina", all else being equal. We refrain from interpreting the other comparisons as they are not significant at the 5% significance level (1 is included in their 95% CI).'
- 'Intercept: we also refrain from interpreting the intercept as it is not significantly different from 0 at the 5% significance level (1 is included in the 95% CI). '

Just like before, it is good to take the model that we have and make predictions about the probability of contracting heart disease from the factors in our model. Again, we can do this with the `plot_model()` function. Also to note, for this complex model, it seems that `plot_model` is the only way to obtain the plots. Our previous version of creating a new dataset is unable to replicate these plots correctly!

```
plot_model(m3, type = "pred", terms = c("age", "chest_pain", "sex"), ci.lvl = NA ) +
  labs(y = "Prob(heart disease)") + 
  theme_classic()

plot_model(m3, type = "pred", terms = c("max_heartrate", "chest_pain", "sex"), ci.lvl = NA ) +
  labs(y = "Prob(heart disease)") + 
  theme_classic()

plot_model(m3, type = "pred", terms = c("max_heartrate", "chest_pain", "sex")) +
  labs(y = "Prob(heart disease)") + 
  theme_classic()
```

| Heart Disease by Age and Chest Pain | Heart Disease by Max Heart Rate and Chest Pain |  Heart Disease by Max Heart Rate and Chest Pain + CI   |
|--------------|--------------|--------------------------|
|  <img width="513" alt="Screenshot 2024-12-27 at 8 44 48 PM" src="https://github.com/user-attachments/assets/0002e7b6-393a-4187-a704-be09233f0352" />  |  <img width="513" alt="Screenshot 2024-12-27 at 8 45 07 PM" src="https://github.com/user-attachments/assets/a6d1c4fd-cd75-4628-8899-01987cb39a66" /> |  <img width="513" alt="Screenshot 2024-12-27 at 8 45 26 PM" src="https://github.com/user-attachments/assets/33e1e294-871b-4ceb-bb3c-aefebf08bc90" /> |

- You may be concerned why there are only three levels showing on the plot! Turns out 'atypical angina' is there, just hidden right underneath 'non-anginal pain'. We can confirm this because in the 'Heart Disease by Max Heart Rate and Chest Pain + CI', we can kinda see its confidence interval shade. Additionally, when looking at the odds ratio of the two- they are almost exactly the same!

#### Model Selection

This is not really related to the core concepts of logistic regression, but very useful to know! We have two approaches to picking variables in our final model. One is kinda tedious and time consuming and it involves testing combinations of several predictors, doing model comparison, and deciding on which one not only reduces a good amount of error but is also not too complex to make interpretation from it reasonable. Another approach which this author recommends is to do **stepwise selection**. This involves using code in which R tests several models for you and returns the best model. We will be using this approach. There are three types of stepwise selection, backward, forward, and mixed selection. We will go with mixed stepwise selection.

```
m5 <- glm(heart_disease ~ (age + sex + chest_pain + max_heartrate)^2, data = dat,
          family = "binomial")
m5_final <- step(m5, direction = "both", trace = FALSE )
Anova(m5_final, type = "III")
```

A pretty way to represent model comparison is by using the `tabl_model()` function in the 'sjPlot' function. We will not do that here.

```
tab_model(m3, m4, m5_final,
  show.ci = FALSE, # remove CI
  show.aic = TRUE, # display AIC
  p.style = "numeric_stars" # display p-values and stars
)
```

#### Quality of a Model

Okay so we have covered a lot so far. We learned how to run a logistic regression, how to interpret the outputs (betas), how to plot the probability of success in the outcome, and how to pick the best model to interpret. The next steps are to assess how well the best model is. 

This is where we start to start to dip our toes into machine learning. Essentially, we will need to test how well our model can predict the outcome of the data it was trained on. As we remember, the fitted values from the model are log-odds, which we can convert into probabilities. What we can do is take those probabilities and add a threshold at .5, where any probability less than .5 will be turned into 0 and any probability greater than .5 will be turned into 1. 

Here we will do just that- I know there are better ways of doing this with functions available for ML, but we will do it in a more quick and dirty approach. Actually, we should use the `confusionMatrix()` function from the 'caret' package.


.... to be continued!!

