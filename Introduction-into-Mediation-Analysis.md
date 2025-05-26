# Overview
This wikipage will be covering the basics to mediation analysis. We will be doing this by running a mediation model on four datasets created by Grok. These datasets were designed to show what a **full mediation**, **partial mediation**, **no mediation**, and **no effect** outputs looks like. Additionally, we will be covering this using the factor stress (two levels), the mediator testosterone (continuous), and the outcome cognition (continuous). We chose these variables specifically since it will help with a meta-analysis that a mediation analysis is being planned for. 

## The Different Pathways in a Mediation Analysis
Before delving into the code or the data to do a mediation analysis, we need to establish exactly what estimates the model is calculating. We can think of these estimates as arrows, which represent the relationship between two variables. For a mediation analysis, there are three pathways to consider + one additional pathway that comes some a separate linear regression.

**Linear regression**: Let's start with the linear regression part. Here we are looking at the relationship between stress (main predictor) and cognitive performance (the outcome). A simple regression will produce a single value (slope) and this value represents the expected change in cognitive performance for every one unit increase in the predictor stress. Since stress has two levels, we will dummy code its level "no stress" to be equal to 0 and its level "stress" to be equal to 1. Therefore, the slope in this context will represent the effect of stress on cognition. In other words, the slope will represent the mean difference in cognition between no stress and stress conditions, while the y-intercept represents the mean of cognition for the baseline group aka no stress. Another important aspect is whether the estimated slope is **significant** or not! The model will produce a slope, no matter what, but we need to know if that slope represents any meaningful relationship between the two variables. Therefore we are also interested in the p-value that corresponds to that slope because it will tell us if the slope is significantly different from 0 or not! The reason why we are covering this in detail is because this slope, in a mediation analysis, represents the **full relationship** between the predictor of interest (stress) and the outcome of interest (cognition), also known as **pathway c**. This relationship in a mediation analysis will be partitioned in a part that is shared with the mediator that explains variance in the outcome and part that is not shared with the mediator that explained variance in the outcome! 

Below we can visualize the regression aspect (direct effect; pathway = c) at the top part of the path-diagram. Again, this produces a single slope and we are interested if whether that slope is significant or not. 

**Mediation analysis**: Now the relationship gets much more complicated because instead of producing a single slope like in simple regression, we are now interested in three of them + the product of two of them! Let's begin, so the first slope of interest represents the relationship between the predictor and the mediator, known as pathway = a. This slope is telling us whether stress and testosterone are related, but more specifically it is investigating whether there are differences in testosterone between no stress and stress groups/conditions. Additionally, in this context the lines are also telling us that stress **is causing** a change in testosterone (however we will take this with a grain a salt). The next slope is that of testosterone (mediator) and cognition (outcome). Here we are seeing if testosterone is in anyway related to cognition. Since both variables are continuous, this slope will basically show if there is a positive or negative relationship between the two, meaning whether an increase in testosterone is associated with an increase in cognitive performance or vice versa. This relationship here is known as pathway = b. The next pathway is known as the **direct effect**, which is pathway = c' (c prime). This slope represents the relationship between the predictor of interest (stress) on the outcome (cognition) AFTER controlling for its effect on the outcome that is shared with the mediator! In other words, this pathway is expected to be smaller than the **full relationship** pathway (pathway = c) because it placed some of that explanatory power in the mediation pathways (pathway = a and pathway = b). Lastly, we are extremely interested in the product (multiplication) between pathway = a and pathway = b because this refers to the **indirect effect**.

What is the point of all of this? Essentially, we want to compare the effect of stress on cognition by comparing the strength of the **direct** and the **indirect effects**. If there is a strong direct effect and weak indirect effect, then that means there is **no mediation** taking place. However, if we have a strong indirect effect and a weak direct effect, then that means there is a **mediation effect**! 


| Visualizing the different pathways in a Mediation Analysis |
|------------------------------------------------------------|
| ![Screenshot 2025-05-25 at 6 48 10 PM](https://github.com/user-attachments/assets/05d6a606-79cf-4cde-9eb4-87c9a1e4503f) |


## Understanding Mediation Through Equations
To fully understand what is going on in this analysis, we must also look how the equations for the pathways mentioned above look like. Mainly, we need to differentiate between **adjusted** and **unadjusted** slopes! Let's begin with unadjusted slopes- these are the full relationship between two variables BEFORE controlling for anything. These are essentially the relationships we can see between variables by plotting before running a model. In contrast, adjusted slopes are relationship between variables that occur after controlling for the effect of another variable. These we can argue in some cases are the more important slopes, because they better represent the true relationship between variables by removing noise in that relationship. Anyway, now that we covered the difference between adjusted and unadjusted slopes, we need to identify from the slopes we are estimating (the pathways), which are adjusted vs which ones are not and why that is the case.

There are essentially three equations that we care about + the product of the indirect effect. 

**Pathway c** (unadjusted slope)

```math

Cognition = \beta_{0} + \beta_{c} \times Stress + \epsilon

```
**Pathway a** (unadjusted slope_

```math

Testosterone = \beta_{0} + \beta_{a} \times Stress + \epsilon

```

**Pathway b and c'** (adjusted slopes)
```math

Cognition = \beta_{0} + \beta_{c'} \times Stress + \beta_{b} \times Testosterone + \epsilon

```

**Indirect effect**
```math

\beta_{a} \times \beta_{b}

```


## Part 1: Full Mediation
We will start by first creating a dataset in R that will represent a full mediation. Let's start by writing out the code that creates this dataset.
```
n <- 100
stress1 <- factor(rep(c("no_stress", "stress"), each = n/2))
stress_dummy1 <- as.numeric(stress1) - 1  # Dummy: no_stress=0, stress=1
testosterone1 <- 500 - 100 * stress_dummy1 + rnorm(n, sd = 50)  # Strong path a: stress reduces testosterone by 100 ng/dL
cognition1 <- 70 + 0.1 * testosterone1 + rnorm(n, sd = 5)  # Strong path b, no c'
data_full <- data.frame(stress = stress1, testosterone = testosterone1, cognition = cognition1)
```
| Data Summary |
|--------------|
| <img width="351" alt="Screenshot 2025-05-25 at 7 50 18 PM" src="https://github.com/user-attachments/assets/09c3c561-7d63-4f28-8ec4-d65bd7b6a2e7" /> |

- We see that there are three variables: stress, testosterone, and cognition. Stress is a categorical variable, specifically it is dichotomous meaning that it contains only two possible values (no_stress and stress). Additionally we see that there are 50 observations for no_stress and 50 observations for stress- therefore our dataset has 100 observations! Next we see that testosterone and cognition are continuous variables, we can see their means for both along with the min and max values.



