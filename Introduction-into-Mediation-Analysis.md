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
**Pathway a** (unadjusted slope)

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


# Part 1: Full Mediation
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

- We see that there are three variables: **stress**, **testosterone**, and **cognition**. Stress is a categorical variable, specifically it is dichotomous meaning that it contains only two possible values (no_stress and stress). Additionally we see that there are 50 observations for no_stress and 50 observations for stress- therefore our dataset has 100 observations! Next we see that testosterone and cognition are continuous variables, we can see their means along with their min and max values.


```
# Let's look at the full effect (pathway c), which is Y regressed on X
data_full %>%
  ggplot(aes(x = stress, y = cognition)) +
  geom_violin() +
  geom_jitter(width = .2) +
  theme_classic() +
  labs(title = "Effect of the Predictor (Stress) on the Outcome (Cognition)\npathway = c (full effect)") + 
  theme(plot.title = element_text(hjust = 0.5, size = 16), 
        axis.title = element_text(size = 14),              
        axis.text = element_text(size = 12))      

# We have pathway a, which is M regressed on X
data_full %>%
  ggplot(aes(x = stress, y = testosterone)) +
  geom_violin() +
  geom_jitter(width = .2) +
  theme_classic() +
  labs(title = "Effect of the Predictor (Stress) on the Moderator (Testosterone)\npathway = a") +
  theme(plot.title = element_text(hjust = 0.5, size = 16), 
        axis.title = element_text(size = 14),              
        axis.text = element_text(size = 12))      

# We have pathway b, which is Y regressed on M 
data_full %>%
  ggplot(aes(x = testosterone, y = cognition)) +
  geom_jitter(width = .2) +
  theme_classic() +
  labs(title = "Effect of the Mediator (Testosterone) on the Outcome (Cognition)\npathway = b (disclaimer this is inaccurate because it shows unadjusted relationship)") +
  theme(plot.title = element_text(hjust = 0.5, size = 16), 
        axis.title = element_text(size = 14),              
        axis.text = element_text(size = 12))  
```

| Pathway c | Pathway a | Pathway b (sorta) |
|-----------|-----------|-------------------|
| <img width="830" alt="Screenshot 2025-05-25 at 9 10 29 PM" src="https://github.com/user-attachments/assets/2545c5b1-b6cb-4c19-b9cf-19832e49819e" /> | <img width="830" alt="Screenshot 2025-05-25 at 9 11 07 PM" src="https://github.com/user-attachments/assets/88f9382e-72c2-4d25-b1fe-7465e0b79fa4" /> | <img width="849" alt="Screenshot 2025-05-25 at 9 19 38 PM" src="https://github.com/user-attachments/assets/f613c8fa-9ddf-4349-85a9-adf443706fd3" /> |

- **Pathway c**: Here we see the relationship between stress and cognition. According to the graph, we can see that the introduction of a stressor results in lower cognitive performance. 
- **Pathway a**: Here we see the relationship between stress and testosterone. According to the graph, we can see that introducing a stressor results in lower testosterone.
- **Pathway b (kinda)**: Here we are seeing the **full relationship** between testosterone and cognition. We see that there is a positive relationship between the two, indicating that higher testosterone is associated with higher cognitive performance. However, pathway b in reality is an adjusted relationship, so to fully see it we would need to run the model first!

### Generating The Estimates (Three Regression Approach)
As mentioned in the *Understanding Mediation Through Equations* section, the slopes that we are interested in calculating can be obtained from three regressions, two of them simple regressions and one multiple regression. These regressions will produce all four pathways that we need (a,b,c,c') and we can multiply a and b to obtain the **indirect effect**, which tells us if there is mediation or not. Below we will **run three models** to demonstrate this:

```
path_c_mod <- lm(cognition ~ stress, data = data_full) # Path c 
path_a_mod <- lm(testosterone ~ stress, data = data_full)  # Path a
path_b_cprime_mod <- lm(cognition ~ testosterone + stress, data = data_full)  # Paths b and c'
```
| path_c_mod summary | path_a_mod summary | path_b_cprime_mod summary |
|--------------------|--------------------|---------------------------|
| <img width="465" alt="Screenshot 2025-05-25 at 10 19 12 PM" src="https://github.com/user-attachments/assets/72931e94-04d7-4767-830b-daa9a194fae9" /> | <img width="465" alt="Screenshot 2025-05-25 at 10 19 28 PM" src="https://github.com/user-attachments/assets/c576d4b1-584e-4ea9-8806-0d0c0e506b95" /> | <img width="490" alt="Screenshot 2025-05-25 at 10 19 46 PM" src="https://github.com/user-attachments/assets/7b09f713-d828-4b3d-a414-da85423a6d4f" /> |

- **Model 1**: Here we see the slope (unadjusted) that predicts cognition from stress. The estimate for `(Intercept)` means that the mean of cognition for the no stress group is 118.903. The estimate for `stressstress` represents the effect, or the difference in group means between 'no stress' and 'stress levels'. Thus, we can interpret this as introducing stress is expected to reduce cognitive performance by a score of 7.976 (pathway c = - 7.976). 
- **Model 2**: Here we see the slope (unadjusted) that predicts testosterone from stress. The estimate for `(Intercept)` means that the mean of testosterone for the no stress group is 501.720. The estimate for `stressstress` represents the effect, or the difference in group means between 'no stress' and 'stress levels'. Thus, we can interpret this as introducing stress is expected to reduce testosterone by 94.400 (pathway a = - 94.400).
- **Model 3**: Here we have two slopes (adjusted), one that predicts cognition from stress while controlling for the effects of testosterone, and the other predicting cognition from testosterone while controlling for the effects of stress. The estimate for `(Intercept)` represents the expected mean cognitive performance for someone in the no stress group that has no testosterone. The estimate for `stressstress` represents the effect, or the difference in group means between 'no stress' and 'stress levels'. The estimate for `testosterone` represents the expected change in cognition for a one unit increase in testosterone. Therefore, we see that the **direct effect** of stress on cognition is 0.87216 (pathway c'), which is **not significant** and that the effect of testosterone after controlling for stress predicts an improved in cognitive performance by 0.09374 (pathway b) for a one unit increase in testosterone (significant).  

**Takeaway**:
- **Pathway a x b**: -8.8491 (p = unknown)
- **Pathway c'**: 0.8722 (p = not significant)
- **Pathway c**: -7.976 (p = significant)
- **Pathway a**: -94.400 (p = significant)
- **Pathway b**: 0.0937 (p = significant)


### Is there Mediation?
From the three models above, we can compare the **direct** and **indirect effects** to see if there is mediation. The direct effect is available in the 3rd model, which is a non-significant 0.87216. The indirect effect can be calculated from the 2nd and 3rd model ($` a \times b = -94.400 \times 0.09374 = -8.8491`$). We don't know if this indirect effect is significant, but since pathway a and pathway b both are, then we can be pretty confident that it is. Therefore, yes there is mediation in this model, specifically there is **full mediation** since the indirect effect is basically explaining away all of the variance in cognition, while the direct effect is explaining none (not significant slope).

### A Better Approach? (Bootstrapping with replacement)
Essentially what we have done so far is solid, but there are a couple of limitations. As mentioned, the three regression approach while getting at the heart of mediation is not able to inform us whether the indirect effect is overall significant or not. We can use additional functions (**Sobel test**) to help us determine this but that leads to another problem, and that's that most of the time the distribution of this interaction is **not normally distributed**. This causes issues because statistics relies on having data being normally distributed to use equations that estimate standard errors and confidence intervals correctly, which then informs us how reliable our estimates are and whether they are **truly significant**. So another approach instead is to use **bootstrapping with replacement**.

**Bootstrapping with replacement**: The concept is pretty straightforward- we take the our original dataset, the one with 100 observations and then we basically pick observations one by one at random until we have a new dataset that also contains 100 observations. The 'with replacement' part means that when we pick an observation at random, that the same observation becomes available again to be picked in the next observation selection. Therefore, this new dataset (**bootstrap sample**) can have duplicate observations form the original dataset and lack observations that were present in the original dataset. This process is repeated 1,000 times, creating 1000 bootstrap samples. Then for each sample, we run a mediation analysis, which will produce 1,000 slopes for pathway a,b, and c'. But more importantly, we care about multiplying all the a's with the b's to produce 1,000  $`a \times b`$ estimates. Since now we have 1,000 of them, essentially we can create a histogram that will represent an **empirical distribution**. We can use this information to literally calculate reliable and robust confidence intervals by noting the $`a \times b`$ estimate that makes up the 2.5% and 9.5% percentile of the distribution (this is known as the **percentile method**). With this confidence interval, we can know whether the indirect effect is significant because of the confidence interval, if the confidence interval contains the value 0 then it is **not significant**. However, if 0 is not within the confidence interval then the indirect effect is **significant**.
 
We can run this in r using the `mediate()` function from the mediate package. To run we need to input the name of the model that calculates pathway a followed by the name of the model that calculates b + c'.

```
med_analysis1 <- mediate(path_a_mod, path_b_cprime_mod, treat = "stress", mediator = "testosterone", boot = TRUE, sims = 1000)
print(summary(med_analysis1))
```

| Takeaway from Three Regression Approach | Mediation Output from Bootstrapping w Replacement |
|-----------------------------------------|---------------------------------------------------|
| <img width="338" alt="Screenshot 2025-05-26 at 10 40 23 AM" src="https://github.com/user-attachments/assets/d0c6629d-bd8f-45ef-b5cd-08ec3bb276ec" /> |  <img width="528" alt="Screenshot 2025-05-26 at 10 31 16 AM" src="https://github.com/user-attachments/assets/ce3f7bfd-23de-45b3-b024-49e6952b2528" /> |

- **ACME**: Average Causal Mediation Effect (a x b; indirect effect)
- **ADE**: Average Direct Effect (c')
- **Total Effect**: c = c' + a x b
- **Prop. Mediated**: Proportion of total effect mediated

Now there is something interesting to address in the output of the bootstrapped mediation output, and that is the Prop. Mediated Estimate. This value is calculated by the following formula:

```math

Prop. Mediated = \frac{ACME}{Total \ Effect} = \frac{a \times b}{c' + a \times b}

```
So in our case, it would look like this

```math

Prop. Mediated = \frac{-8.849}{-7.976} = 1.109

```

Now this should raise an alarm because when we report a proportion, the value should be between 0-1, where 0 indicates 0% of something being explained and 1 indicates 100% of something being explained. Thus in our results, we have 111% of something being explained, which is not possible, so what exactly is going on? 

Well first let's establish exactly what this proportion is, which is essentially a value indicating the percentage of the variance from cognition explained by stress that is shared with the mediator. Thus if the value is 1, which means 100%, then that means 100% of the variance of cognition that can be explained by stress, is also fully explained through the mediator! Thus the mediation explained everything and this is a true mediator/this is **full mediation**.

Why is our mediation proportion larger than 1? The explanation boils down to two things, the first is that we have **opposite signs of direct and indirect effects** and the other is due to the **suppression effect**. Starting with the former, this is just a consequence of algebra when working with already calculated estimates. For our data, our model produced an indirect effect estimate that was negative (-8.849) and a direct effect estimate that was positive (0.872). These estimates were calculated because they best represent the data- the consequence is that when we add them to produce the total effect (-8.849 + 0.872 = -7.977), this sum when divided from the direct effect will produce a value greater than 1. So now then, since the algebra is correct the question is why are the estimates being produced weirdly like this that the algebra gives us a mediation proportion greater than 1, and that is due to the suppression effect. What is happening with our data is that our mediator is just very very strong AND it happens to be negatively related with our outcome, so by estimating the mediator as -8.849, to keep the original math the same as the relationship between stress and cognition to be -7.977, this full effect has to be basically weakened to 0, but then even that is not enough, and it has to be forced to be a positive non-significant value. 

Essentially, the take home message from this mediation proportion value is that we can ignore but basically it is telling us that the mediation effect in this model is extremely strong, which is good because this dataset was devised to showcase that! 

# Part 2: Partial Mediation
The full mediation section was very detailed on purpose. Starting with these next sections there will not be as much detail to reduce on redundancy- but in this case we will be copying the same code as above but in a dataset that was created to produce a partial mediation output from the model. 