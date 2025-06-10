# Overview
This wikipage will be comprehensive and detail the difference between fixed effects and random effects models used in meta-analysis. This guide will include generated dummy data by AI, model specification, and model output interpretation.

# Equations for meta-analysis
Below we will be covering equations that are good to know to run meta-analysis. We will be focusing specifically on effect sizes that are used to compare mean differences between two levels of a factor (group differences). Since we are working with samples (not populations), notations for means and standard deviations will use sample notation. 

## 1. Pooled Standard Deviation
The pooled standard deviation is basically a combination of the standard deviations for the treatment group and the control group. For our meta-analysis, this will be a combination of standard deviations between before stress condition and after stress condition. This math here is basically to calculate a value that will be used to standardized mean differences when calculating an effect size. Thus, this value is something we will calculate for each study for it to function as a denominator. 

```math

SD_{pooled} = \sqrt{\frac{(n_{pre} - 1)s_{pre}^2 + (n_{post} - 1)s_{post}^2}{n_{pre} + n_{post} - 2}} 

```
Where:
- $`n_{pre}`$: The sample size before a stressor is introduced
- $`n_{post}`$: The sample size after a stressor is introduced
- $`s_{pre}`$: The standard deviation of cognitive performance before a stressor is introduced
- $`s_{pst}`$: The standard deviation of cognitive performance after a stressor is introduced 

## 2. Cohen's d
This is how we calculate our **effect size**, which represents how much influence a predictor has on our outcome of interest. In our meta, our main effect size of interest will tell us how stress influences cognitive performance. We will expect most of our effect sizes to be negative, which means stress has a **negative** effect on cognition. The math for this is pretty simple, we are subtracting the mean performance of cognitive ability after stress by the mean performance of cognitive ability before stress. However subtracting mean differences is not enough, this needs to be **standardized** to make them comparable across studies. Standardization essentially means we are removing the units of the outcome or changing the units into standard deviations, and we can accomplish this by dividing the mean difference by the pooled standard deviation ($`SD_{pooled}`$).   

```math

d = \frac{\bar{x}_{post} - \bar{x}_{pre}}{SD_{pooled}}

```

Where:
- $`\bar{x}_{post}`$: Mean cognitive performance after being stressed
- $`\bar{x}_{post}`$: Mean cognitive performance before being stressed
- $`SD_{pooled}`$: The pooled standard deviation from equation 1

## 3. Hedges' g
We have calculate effect sizes by using the formula for Cohen's d, but there is a problem. These effect sizes are **biased**, meaning that if used as is in our model, we will produce inaccurate estimates (aka our conclusions would be wrong). This is because calculate Cohen's d for each study does not fully take into account the sample size, thus, studies of different samples sizes in our model will be considered to have the same level of important, which this is not true. Instead, we want effect sizes derived from larger sample sizes to be considered more important, or have more weight- this is because a larger sample size decreases standard errors, making our calculate effect size **more reliable**. Therefore, we can introduce a **correction factor** into our Cohen's d estimate to produce Hedges' g ($`g`$), which is a better version of Cohen's d ($`d`$).

```math 
g = d \times J
```
where:
- $`g`$: Represents Hedges' g
- $`d`$: Represents Cohen's d
- $`J`$: Represents the correction factor (now this is **not** actually the correct equation but its close enough- it was designed by the same person)

```math 
J = 1 - \frac{3}{4(n_{post} + n_{pre}-2) - 1}
```
- $`n_{post} + n_{pre}-2`$ represents the total degrees of freedom

## 4. Standard Error of Hedges' g
Now that we have the bias addressed by calculating Hedges' g in the previous section, we need to now calculate the standard error for this estimate. We simply cannot use the traditional standard error equation ($`SE_{x} = \frac{SD_{x}}{\sqrt{n_{x}}}`$). Instead, we will be using the equation below. This basically tells us a value that if we multiply by ~ 2 and then subtract from and add to Hedges' g, which would produce two values, that we are 95% confident the estimate is within that range. Basically we use standard errors to calculate 95% confidence intervals, which will become important later. Additionally, by eye we can compare standard errors across effect sizes from all the studies, and use that to see if one study has a lot more uncertainty than another. 

```math
SE_{g} = \sqrt{\frac{n_{pre} + n_{post}}{n_{pre}n_{post}} + \frac{g^2}{2(n_{pre} + n_{post})}}
```



# Part 1: Fixed-Effects Model
