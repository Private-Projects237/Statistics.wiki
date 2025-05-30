# Overview
The goal of this wikipage is to explain how to do power analysis for linear mixed-effects models. We will start by first generating data in which a linear mixed effects model would be appropriate for, run the model, and then use functions to see if our model has enough power and if not what sample size will be required to have enough power!

## A Quick Review in Linear Mixed-Effects Models Notation
A quick review, linear mixed-effects models are used when we have data that is nested within some cluster that is **random**. This means that we have observations that are not fully independent of each other, aka there is some correlation present from this cluster that needs to be controlled for. Failing to do so will result in over inflated standard errors for the fixed effects (type 1 errors). We call this cluster **random** to differentiate it from a **fixed effect**. In the latter, we are interested in seeing the predictive power of a factor on the outcome. In the former, we are using this variable more to partition the variance of the outcome into a part related to the cluster influence and a part related to the individual. Therefore, being able to separate the variance from the outcome that is attributed to the individual vs context/environmental factors is important because then we can see what factors are predictive of either!

An empty linear mixed-effects model takes on the following formula:
```math
Y_{ij} = \gamma_{00} + u_{0j} + r_{ij}

```
Where:
- $`Y_{ij}`$: Is the outcome or the score of individual *i* in group/cluster *j*
- $`\gamma_{00}`$: Is the fixed intercept that represents the grand mean of Y across all individuals and clusters
- $`u_{0j}`$: Represents the **random effect** of being in group *j* (its deviation from the average effect), usually assumed $`u_{0j} \sim N(0,\tau^2)`$
- $`r_{ij}`$: Represents the residual or the unexplained portion of the model for individual *i* in group/cluster *j*. It is assumed $`r_{ij} \sim N(0,\sigma^2)`$


Now that we understand what the model looks like, we can now introduce predictors into the model and contextualize it to our dummmy data example. We will use this formula instead moving forward: 
```math
Y_{ij} = \gamma_{00} + \beta_1x_{1ij} + \beta^*_2x_{2ij} + u_{0j} + r_{ij}
```

Where:
- $`Y_{ij}`$: Child *i* in household *j*'s score on the outcome variable (academic performance)
- $`\gamma_{00}`$: The expected score of child *i* who is not DD and is at the grand mean average in age
- $`\beta_1x_{1ij}`$: The fixed effect of DD (noDD = 0; DD = 1)
- $`\beta^*_2x_{2ij}`$: The effect of age that is grand mean centered ($`age_{ij} - \bar{age}`$)
- $`u_{0j}`$: The random effect of being in cluster *j*
- $` r_{ij}`$: Unexplained variance (or residuals) of child *i* after taking into account effects of age, DD status, and cluster *j* on the outcome. 

## Generating the data
We will be generating a dataset that contains four variables:
- **fam_id**: This is the househould ID, representing that two children live in the same household 
- **age**: This is the child's age (4-18 years)
- **dd**: This is whether the child has DD or not (0 = noDD, 1 = DD)
- **score**: This is the outcome variable of interest (academic performance)

Next we need to specify what the relationship between the fixed and random effects is to the outcome variable. Therefore, we will be generating data that is expected to model the outcome with the following slopes:

**Our Final Random Intercepts Model:**
```math
Y_{ij} = 50 - 2dd_{ij} + 0.5(age_{ij} - \bar{age}) + u_{0j} + r_{ij}
```

**Distribution of the random effects:**
```math
u_{0j} \sim N(0, \tau^2)
```
```math
r_{ij} \sim N(0, \sigma^2)
```
Notice that we are not placing any coefficients in front of the **random effect** portion of the model- that's because it would not make sense to do so. These are just variables that capture differences between the influence of cluster *j* from the grand mean 50 and the error for child *i*, which is the deviation of the observed value from the predicted value. Instead, we describe the characteristics of these variables by how much variation there is, with the variance of the cluster effect being $`tau^2 = 3^2`$ and the variance of the residual being $`\sigma^2 = 5^2`$ (except when we create this we will be using the standard deviation). Therefore, the strength of the random effects is determined by the variances we choose for them. 


### Generating the Data in R 

Below we will be generating data that should produce the estimates of this model. The dataset will have **200 observations**. There will be 100 household IDs, and two children within them (one DD and one not DD). Ages will be uniformly distributed ranging from 4 to 18 years.

```
# Load in packages
library(lme4)
library(simr)
library(dplyr)

set.seed(123)

# Parameters
n_families <- 100 # Number of families
children_per_fam <- 2 # Number of children within a family
N <- n_families * children_per_fam # Total sample size

# Simulate family IDs
fam_id <- rep(1:n_families, each = children_per_fam) # Generating family IDs

# Simulate age (uniform 4–18)
age <- runif(N, min = 4, max = 18) # Generating an age variable

# Simulate DD status: within each family, one DD and one noDD
dd <- rep(c(0,1), times = n_families) # generating a DD status variable

# Fixed‐effect coefficients
beta_0 <- 50  # gamma_00, the expected value of performance for a noDD child at the mean age
beta_dd <- -2   # The effect of dd = 1, aka having DD
beta_age <- 0.5  # The effect of age (expected increase in the outcome by a one unit increase in age)

# Random intercepts for family (distribution)
sd_fam <- 3 # family‐level SD- how influential it is
u_fam <- rnorm(n = n_families, mean = 0, sd = sd_fam)
rand_int <- u_fam[fam_id] # Make sure each child within a family has the same family effect (aka effect of j)

# Residual error (distribution)
sd_res <- 5 # The standard deviation of the residual error (part not explained by the model)
epsilon <- rnorm(N, sd = sd_res)

# Generating our outcome from the specified effects and distribution of random effects
score <- beta_0  + beta_dd * dd + beta_age * age + rand_int  + epsilon

# Put into a data frame
dat <- data.frame(
  fam_id = factor(fam_id),
  age    = age,
  dd     = factor(dd, labels = c("noDD","DD")),
  score  = score
)
```

### Visualizing our data

We can look at how the difference variables in our dataset have a direct impact on our outcome. Visualizing the data is a great way to confirm that what we intended on doing actually manifested in the data. 

```
# Visualize the data
ggplot(dat, aes(x = dd, y = score)) +
  geom_boxplot() +
  geom_jitter(width = .2, size = 1) +
  theme_classic() +
  labs(title = "Visualizing the effect of DD status on score")

ggplot(dat, aes(x = age, y = score)) +
  geom_point() +
  geom_smooth(method = "lm", se = F, color = "black") +
  theme_classic() +
  labs(title = "The relationship between age and score")

ggplot(dat, aes(x = fam_id, y = score)) +
  geom_point(size = .75) +
  coord_flip() +
  theme_classic() +
  labs(title = "The influence of household on score")
```

| Effect of DD Status (Fixed Effect) | Effect of Age (Fixed Effect) | Effect of HouseHold (Ordered; Random Effect) |
|------------------------------------|------------------------------|----------------------------------------------|
| <img width="630" alt="Screenshot 2025-05-29 at 6 58 09 PM" src="https://github.com/user-attachments/assets/dca5b103-3e7e-4d72-88c2-6317cae559c1" /> |  <img width="630" alt="Screenshot 2025-05-29 at 6 58 39 PM" src="https://github.com/user-attachments/assets/11206c94-5b9b-4a58-adf1-f3b37105f343" /> | <img width="603" alt="Screenshot 2025-05-29 at 7 07 05 PM" src="https://github.com/user-attachments/assets/e4da216b-c595-4c26-964b-018687632d7c" />|


- **Plot 1**: Here we can see the clear effect of DD status. We specified the model so that being DD would produce a mean difference of -2 compared to noDD. When comparing the box plots between groups, we see that the mean of DD looks lower than that of noDD as expected.
- **Plot 2**: Here we see the relationship between age (continuous) and score (continuous). Putting a line of best fit on the scatter plot shows that there is a positive relationship between the two, which matches with the coefficient that we specified for the effect of age on the outcome.
- **Plot 3**: This plot here is showing us that when looking at average performance by households, that there are major differences! Notice one household has an average performance of ~46 while another an average performance of ~64. 

**Note**: All three plots above are showing us the **unadjusted** relationships between a predictor and the outcome. Visualizing these plots after running the model will be different because now the relationship between a predictor and the outcome will be controlled for by the effects of the other predictors and random effects in the model.

### Running the model
Now that we fully understand what is going on in our data, we can run our model to see if the estimates from the output match out expectations.

```
m1 <- lmer(score ~ dd + age + (1 | fam_id), data = dat)
summary(m1)
```

| Model Output |
|--------------|
| <img width="640" alt="Screenshot 2025-05-29 at 7 15 12 PM" src="https://github.com/user-attachments/assets/6988d809-927f-4670-b9f7-b43ac6050d3a" /> |

| Model Parameter | Variable Type | What we specified | What was Estimated by the Model |
|-----------------|---------------|-------------------|---------------------------------|
| $`\gamma_{00}`$ | fixed effect | 50 | 49.3158 |
| $`\beta_1x_{1ij}`$ | fixed effect | -2 | -2.8111 |
| $`\beta^*_2x_{2ij}`$ | fixed effect | 0.5 | 0.5882 |
| $`u_{0j}`$ | random effect | sd = 3 | 2.405  |
| $`r_{ij}`$ | random effect | sd = 5 | 5.124 |

Overall its not a perfect replication of what we specified, and it is not supposed to be! The values we got visually seem very close to what we specified, showing that our model works and that we created our data as intended!

## Effect Size
The effect size in these models is very tricky, and I still have not figured out the correct approach to do this. Several articles on the internet are claiming that we should not even bother- however that is not how I role. The problem with calculating effect sizes for these types of models is that effect sizes in traditional simple or multiple regressions do not have variance partitioned into cluster and individual contributions. Instead, the variance is only related to the individual. Therefore, when we calculate the effect size, these values will represent how much variance was explained by the model for the individual variance. In mixed-models, these same functions will completely ignore variance explained from the group level or will not be able to capture it accurately. So these are the limitations we live with and we will proceed.

An easy function we can use is the `t_to_eta2()` function, where it takes the information from a t-statistic plus the degrees of freedom and converts it into partial eta squared. We can do this below based on the output of our summary.

```
# Calculate effect size (limitation)
t_to_eta2(-3.869, 97.4056)
t_to_eta2(5.703, 190.6984)
```

| Partial Eta Squared of our Fixed Effects |
|------------------------------------------|
| <img width="343" alt="Screenshot 2025-05-29 at 8 18 16 PM" src="https://github.com/user-attachments/assets/5b9a1986-ba04-45ae-aa7f-5da4e265d7b7" /> |

###


