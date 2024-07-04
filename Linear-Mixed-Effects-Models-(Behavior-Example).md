# Overview

To explain some concepts and code in R that are used for linear mixed effects model analysis for behavioral data.

## Disclaimer

The following document assumes that the assumptions for running a linear-mixed effects model have been met. 

## Packages

- The `lme4` package brings forth the `lmer()` function. This is the function that runs the linear mixed effects model.
- The `lmerTest` package provides p-values to the model created from using `lmer()`
- The `car` package allows you to use the `Anova()` function, which is a substitute to the `summary()` function that is used on the object that saves the model.
- The `emmeans` package allows you to use the `emmeans()` function which allows you to do pairwise comparisons.

```
library(lme4)
library(lmerTest)
library(car) 
library(emmeans)
```

## Example data

We will be using the GnG behavioral data for the Pilot Analysis as an example. For this dataset, what matters are four variables.
- ID: The ID of the participant
- Trial.Type: Whether the trial was a Go or a No-Go trial
- Day.Type: Which testing day it occurred on
- trial.mean.correct: The dependent variable that is a grand average of proportion of correct trials

The goal of this data is to identify if the dependent variable (trial.mean.correct) is influence by either Trial.Type, Day.Type, and their interaction. When we do an interaction analysis in this example, this is needed to compare if the dependent variable of a trial.type on day x is significantly different than that same trial.type on day y. This will make more sense when we create graphs.  

## The purpose of multilevel modeling

Typically, multilevel modeling is described cross-sectionally. This means the emphasis is dividing predictor variables as either lower-level units (level-1 units) or higher-level groups (level-2 units) which the level 1 predictors are nested in. In our case, we are going to be approaching this from a longitudinal perspective. We can make this distinction by what variable we choose for the random effects `(1|'variable')`. This variable decides how the intercepts vary. In a cross-sectional study this variable would be 'school', but for longitudinal data we will use 'ID'. Another important distinction (however not yet verified for certain) is that subjects will have an average value for each of the levels of the categorical predictor variable chosen. They should not, for example, have 10 values which all indicate performance on a trial if the trial type is the same- instead they must be averaged!

## Correct vs Incorrect dataset up

If we are interested in understanding how day type (Day 1, Day 2, Day3) and trial type (Go, No-Go) both affect performance (trial.mean.correct), then the data must be in the format below where essentially each subject has the same number of rows as the product of the predictor levels (3 x 2 = 6). 

### **Correct:**

![Correct dataset](https://github.com/Private-Projects237/Statistics/assets/81386436/9b761289-eeac-4abc-b6d9-e2d66dad692f)

However, if we are interested in only understanding how day type (Day 1, Day 3, Day3) influences performance (trial.mean.correct), the table above would be the **wrong** way to set up the data. This is because each subject should have three rows but the data contains six. They must be averaged. The table below is the same as top with the Trial.Type column removed to drive the point home on why this would be incorrect. 

### **Incorrect:**

![Incorrect dataset](https://github.com/Private-Projects237/Statistics/assets/81386436/f3931acb-b882-4df2-9272-f6207aa0841c)

## Running a linear-mixed effects model

Because our dataset is in the correct format to run the model, we can go ahead and do so with the following code. 

We run the model using the `lmer()` function and set 'ID' as the variable that has random effects `(1|ID)`. The `Day.Type * Trial.Type` portion is telling the model we are looking for main effects of both 'Day.Type' and 'Trial.Type' and also looking for their interaction. Meaning are any of these three predictors significant at predicting the outcome variable? 

```
# Select the variable of interest for quality checking purposes
Pilot.Sample.GnG2 <- select(Pilot.Sample.GnG, ID, Trial.Type, Day.Type, trial.mean.correct)

# Run a linear mixed effects model predicing GnG accuracy from Day Type and Trial Type
trial.mean.correct.model <- lmer(trial.mean.correct~ Day.Type * Trial.Type + (1|ID), Pilot.Sample.GnG2)
```

## Checking the omnibus output 

In stats class, we learned that an omnibus test is a test with a lot of power that tells you if any of the predictor's levels lead to outcomes that are significantly different from each other. The test does not tell you where but if that is the case then they are followed up with post-hoc tests. To run the omnibus test for a linear mixed effects model we can use the `Anova()` function from the `car` package. Notice we are using the argument `type == "III"`, this is because we want to obtain significant from type III sum of squares. According to ChatGPT, type III sum of squared when we are more interested in an interaction and type II sum of squares are used when we are interested in main effects.   

```
# Run an omnibus test
Anova(trial.mean.correct.model, type = "III")
```

The outcome shows we have:
- Main effect of 'Day.Type'
- Main effect of 'Trial.Type'
- No interaction effect


![Omnibus test](https://github.com/Private-Projects237/Statistics/assets/81386436/9fc30154-45c4-4767-a5c9-b33733931a9a)

**Interpretation**: These results show that 
- 1) the outcome variable is significantly different when averaged and compared across day types; 
- 2) the outcome variable is significantly difference when averaged and compared across trial types; and 
- 3) the outcome variable is not significantly difference when the same trial type is compared across different days.

## Running follow-up tests (emmeans)

The `emmeans()` function from the `emmeans` package is computing the 'estimated marginal means (EMM)' for each specified factor. EMM is also known as the least-square means. According to ChatGPT, these calculated EMMs are basically group means (in contrast to the grand mean) that are compared to each other, however, they have been adjusted prior to comparison to isolate the effect of the factor/s of interest. Therefore, if outcome group means created by the levels of a factor are statistically different from each other, then this function will capture it. 

From the results of the omnibus test, we know that we can appropriately run the `emmeans()` function on group means created by the factor 'Day.Type' and 'Trial.Type', respectively, but not their interaction. We use the argument `pairwise` to make pairwise comparison. This means exactly as it sounds, we take all of the levels from a factor and pair them up (a comparison between one level and another), this is done from all possible pairs (ex: 1-2, 2-3, 1-3). 

When we run this function with an interaction, we are basically comparing group means from all different group combinations that can be created by the two factors (3 x 2 = 6). Each of these subgroups are paired with the others to look for differences from all possible pairs. From these factors and their levels this produces 15 possible pair combinations/comparisons. 

```
# Get further insight
emmeans(trial.mean.correct.model, pairwise~ Day.Type)
emmeans(trial.mean.correct.model, pairwise~ Trial.Type)
emmeans(trial.mean.correct.model, pairwise~ Day.Type * Trial.Type)
```

**First Output**: This output is a correct interpretation of the relationship between the factor 'Day.Type' and the outcome variable 'trial.mean.correct'. The top table shows us the EEM for each level of the factor under the `emmean` variable. Next to it we can see the standard error (SE). Notice it did control for the effects of `Trial.Type` since it is mentioned in the middle portion of the output. For the second table, we can view the `p.value` column which tells us which pairwise comparison leads to a statistically significant difference in the outcome. In this analysis, this was the case for baseline to sleep deprivation comparison and exercise to sleep deprivation comparison. We know on which day performance was better by looking at the `emmean` values. 

![first output](https://github.com/Private-Projects237/Statistics/assets/81386436/fd701828-7b0e-44aa-ab18-748e14364de6)

**Second Output**: This output is also a correct interpretation of the data. Here we have one pairwise comparison since there are only two levels to this factor. We can think of this almost like a t-test. Again, the `emmean` variable in the top table shows us the mean performance of the dependent by Go and No-Go trials. This shows that performance on the No-Go trials were better than the Go trials. Again, these means take into account the effects of Day.Type and it is mentioned in the middle output portion. Lastly, when looking at the `p.value` column we see that the pairwise comparison is statistically significant. 

![second output](https://github.com/Private-Projects237/Statistics/assets/81386436/93e01625-2d92-4900-82ec-fa59793026a0)

**Third Output**: This output is essentially meaningless because the interaction between 'Day.Type' and 'Trial.Type' was not significant in the omnibus test. The output is here to demonstrate the number of pairwise comparisons that are created from introducing a factor with 3 levels and one with two levels (it creates 15 pairwise comparisons). Even though someone of these pairwise comparisons are significant, we cannot report them as such. 

![third output](https://github.com/Private-Projects237/Statistics/assets/81386436/4e3a5aa8-2c33-4262-a648-c9793ff3b7a8)


## Visualizing the data

We can also understand statistics by visualizing our data. We can do this by using functions from the `ggplot2` and `ggpurs` packages. The former allows us to visualize our data with a graph of our choice and the latter adds significance levels on top. We will use code to create pretty bar graphs using different functions apart of ggplot. The main function to consider is `stat_summary()` which takes in many arguments and is used to create the bar graphs and the respective error bars. From the `ggpurs` package, we can use the function `stat_compare_means()` to create the astrick lines. To decide which astrick lines to create, we need to create a list in which the elements have the names of the pairwise comparisons of interest. 

## Main effect of Trial.Type

```
# Create a list with each element being a pair-wise comparison
trial.type.comparisons <- list( c("Go", "No-Go"))

GnG.trial.main.plot <- Pilot.Sample.GnG2 %>%
  ggplot(aes(x = Trial.Type, y = trial.mean.correct, fill = Trial.Type)) +
  stat_summary(fun = "mean",
               geom = "bar",
               position = "dodge",
               color = "black",
               width = .5) +
  stat_summary(fun.data = mean_cl_normal,
               geom = "errorbar",
               width = .15,
               position = position_dodge(.7)) +
  scale_y_continuous(expand = c(0,0), limits = c(0,1.1)) + 
  guides(fill=guide_legend(title="Trial Type")) +
  stat_compare_means(comparisons = trial.type.comparisons, label = "p.signif") +
  theme_classic() +
  labs(title = "GnG Performance by\nTrial Type",
       x = "Trial Type",
       y = "Proportion of Correct Responses") +
  scale_fill_manual(values=c('white','darkgrey')) +
  theme(plot.title = element_text(size = 12,
                                  hjust = 0.5),
        axis.title = element_text(size = 10, 
                                  face = "bold"),
        axis.text = element_text(size = 10))
```

![GnG trial main](https://github.com/Private-Projects237/Statistics/assets/81386436/61e98caa-4d95-498a-988e-547afc7fccde)

## Main effect of study days (stress conditions)

We only picked two comparisons because those were the ones that were significant. We could add in an element to the list with the last pairwise comparison if we wanted. 

```
# Create a list with each element being a pair-wise comparison
day.type.comparisons <- list(c("Day 2", "Day 3"),
                             c("Day 1", "Day 3"))


GnG.day.main.plot <- Pilot.Sample.GnG2 %>%
  ggplot(aes(x = Day.Type, y = trial.mean.correct, fill = Day.Type)) +
  stat_summary(fun = "mean",
               geom = "bar",
               position = "dodge",
               color = "black",
               width = .6) +
  stat_summary(fun.data = mean_cl_normal,
               geom = "errorbar",
               width = .15,
               position = position_dodge(.7)) +
  scale_y_continuous(expand = c(0,0), limits = c(0,1.3)) + 
  guides(fill=guide_legend(title="Day Type")) +
  stat_compare_means(comparisons = day.type.comparisons, label = "p.signif") +
  theme_classic() +
  labs(title = "GnG Performance across\nStress Conditions",
       x = "Trial Type",
       y = "Proportion of Correct Responses") +
  scale_fill_manual(values=c('white','lightgray','black')) +
  theme(plot.title = element_text(size = 12,
                                  hjust = 0.5),
        axis.title = element_text(size = 10, 
                                  face = "bold"),
        axis.text = element_text(size = 10))
```

![GnG day main](https://github.com/Private-Projects237/Statistics/assets/81386436/3850c82e-9566-4e96-b1d1-9c23b2d6173c)


## Lack of interaction plot

I was too lazy to figure out how to make lines within each trial type but nothing was significant anyway so this can be a problem to figure out for another day. 

![GnG](https://github.com/Private-Projects237/Statistics/assets/81386436/1a769432-d729-4e1c-ac0e-61ece2a54294)
