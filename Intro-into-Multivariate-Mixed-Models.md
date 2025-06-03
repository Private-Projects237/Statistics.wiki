# Overview
Here we will discuss how to run multivariate mixed models in R by using `lmer()` from the 'lme4' package and `MCMglmm()` using the 'MCMglmm' package. We will simulate data that closely parallels data currently being collected for the KBB project. The goal is to explain how to use either approach, what are their pros and cons, compare how they can be beneficial compared to typical univariate models, and discuss how to calculate power from these models + identify sample sizes needed to find 80% power for an underpowered fixed effect of interest (`KBB_DD_Status`).  


## Data Generation
The dataset below will be created from 5 variables:
- `houseID`: A household ID identifier- there are 50 of them
- `childID`: This is a unique identifier to all children that data was collected from - there are 118 children
- `KBB_DD_Status`: Tells us whether the child has DD (1) or not (1), about 37% of the children have DD
- `digitLetterSpan`: Performance for a child in the digit letter span task
- `trianglesScore`: Performance for a child in the triangles task

The dataset was created to be in *wide format*. This means there are 118 observations, one for each child. There are 1-4 children nested within a household. A latent construct called `true_iq` was created in the data. This normal distribution of scores was used to generate both `digitLetterSpan` and `trianglesScore`. By doing this, these two outcomes will be expected to be correlated with each other. An effect of household was also given named `u_house`- this will ensure we will some some variability for the cluster level intercepts. Error was introduced into the creation of the outcomes with `error1` and `error2`, thus changing this parameter will influence how well the model fits the data. 

From the code below, we want to generate outcomes where some of the variance is explained by `KBB_DD_Status`, a dichotomous variable where 0 indicates a child has no DD and 1 indicates that they do. The average effect of DD on digit letter span should be -3 and -2.5 on triangles. Additionally we set both outcomes to correlate with each other roughly to 0.7. 

```
# Load in packages
library(tidyverse)
library(ggplot2)
library(psych)
library(lme4)
library(lmerTest)
library(effectsize)
library(MCMCglmm)

# Set seed
set.seed(123)

# 1) Create household/child structure as before:
n_house <- 50
houseID <- paste0("H", sprintf("%03d", 1:n_house))
kids_per_house <- sample(1:4, n_house, replace = TRUE)

dat <- map2_df(houseID, kids_per_house, function(h, k) {
  tibble(houseID = h, childID = paste0(h, "_C", 1:k)
  )
})

# 2) Assign child-level status:
n_child <- nrow(dat)
dat$KBB_DD_Status <- rbinom(n_child, 1, 0.4)

# 3) Simulate a true child IQ:
true_iq <- rnorm(n_child, mean = 0, sd = 5)

# 4) Simulate one random intercept per houseID (SD = 2.0):
house_effects <- tibble(houseID = houseID, u_house  = rnorm(n_house, mean = 0, sd = 2.0))

# 5) Join the house effect back to each child:
dat <- dat %>%
  left_join(house_effects, by = "houseID")

# 6) Create a numeric version of houseID (helps label for power curve)
dat$houseID_num <- as.integer(factor(dat$houseID))

# 7) Simulate residual errors at the child-outcome level:
error1 <- rnorm(n_child, 0, 3)
error2 <- rnorm(n_child, 0, 3)

# 8) Now include u_house in each outcome
dat$digitLetterSpan <- 10  - 3 * dat$KBB_DD_Status + true_iq + dat$u_house + error1
dat$trianglesScore <- 8 - 2.5 * dat$KBB_DD_Status + 0.7 * true_iq + dat$u_house + error2
```

## Brief Data Description
We can use functions from the 'psych' package to get quick descriptives of our data between groups (DD vs noDD).

```
# Check the effect of KKB_DD_status
describeBy(dat$digitLetterSpan, dat$KBB_DD_Status)
describeBy(dat$trianglesScore, dat$KBB_DD_Status)
```

| Mean Difference Between Groups for Both Outcomes |
|--------------------------------------------------|
| ![Screenshot 2025-06-01 at 9 52 03 PM](https://github.com/user-attachments/assets/e37e180c-992e-459d-a0c2-40d44f269e8b) |


## Visualize the data

```
# Visualize the unadjusted fixed effect influence the outcomes
dat %>%
  pivot_longer(cols = c(digitLetterSpan, trianglesScore),
               names_to = "Task",
               values_to = "Score") %>%
  mutate(KBB_DD_Status = factor(KBB_DD_Status)) %>%
  ggplot(aes(x = KBB_DD_Status, y = Score, fill = Task)) +
  geom_boxplot() +
  labs(title = "Effects of DD Status on Digit Letter Span and Triangles") +
  theme_classic()

# Visualize the relationship between the outcomes
dat %>%
  ggplot(aes(x=digitLetterSpan, y=trianglesScore)) +
  geom_point() +
  geom_smooth(method = "lm", se = F, color = "black") +
  labs(title = "Correlation in performance between Digit Letter Span and Triangles") +
  theme_classic()

# Visualize the variability in child performance
dat %>%
  mutate(compositeScore = digitLetterSpan + trianglesScore) %>%
  group_by(childID) %>%
  summarize(mean_composite = mean(compositeScore)) %>%
  mutate(childID = fct_reorder(childID, mean_composite)) %>%
  ggplot(aes(x = mean_composite, y = childID)) +
  geom_point(size = 1) +
  labs(
    x = "Child Mean Composite Score",
    y = "childID (ordered)",
    title = "Children Ordered by Average Composite Score"
  ) +
  theme_classic()

# Visualize the influence of Household on both outcomes averaged
dat %>%
  mutate(compositeScore = digitLetterSpan + trianglesScore) %>%
  group_by(houseID) %>%
  summarize(mean_composite = mean(compositeScore)) %>%
  mutate(houseID = fct_reorder(houseID, mean_composite)) %>%
  ggplot(aes(x = mean_composite, y = houseID)) +
  geom_point(size = 2) +
  labs(
    x = "Household Mean Composite Score",
    y = "houseID (ordered)",
    title = "Households Ordered by Average Composite Score"
  ) +
  theme_classic()

```

| Effect of DD on Both IQ Tasks | Correlation Between the IQ Measures (Outcomes |
|-------------------------------|-----------------------------------------------|
|![Screenshot 2025-06-01 at 9 53 51 PM](https://github.com/user-attachments/assets/c08ba21a-fd1a-4f6b-a67d-7760d8bc5f20) | ![Screenshot 2025-06-01 at 9 54 27 PM](https://github.com/user-attachments/assets/c2b05e5a-e2de-4857-94ab-a319ec1f59c9) |

| Differences in Composite IQ Across Children (Individual Level )| Differences in Composite IQ Across Households (Group Level) |
|----------------------------------------------------------------|-------------------------------------------------------------|
| ![Screenshot 2025-06-01 at 9 57 19 PM](https://github.com/user-attachments/assets/85ff54ed-29d7-4c8d-bf5d-8dac7a2f506d)| ![Screenshot 2025-06-01 at 9 55 05 PM](https://github.com/user-attachments/assets/feb1a7bd-718a-4944-9c6b-4d8407275a61) |


# Part 1: Univariate Model Approach
We can start by discussing the univariate model approach. This simply means that we have a single outcome in our model. Therefore, we will be running the same mixed model on two outcomes separately. We will specify the `KBB_DD_Status` fixed effect and introduce `houseID` as the cluster level random effect to account for dependencies within our data. 

```
## Part 1: Running the models separately 
uni_mod1 <- lmer(digitLetterSpan ~ KBB_DD_Status + (1|houseID_num), data = dat)
uni_mod2 <- lmer(trianglesScore ~ KBB_DD_Status + (1|houseID_num), data = dat)

# Obtain their summaries
summary(uni_mod1)
summary(uni_mod2)
```

Below we have the output of the two models. For the random effects, we see that there is some variability from the household random intercepts, which is a good thing. However, we are mostly interested in the KBB_DD_Status fixed effect. As we can see, the estimate is negative as we expected but they are kinda off from what we programmed initially during the outcome creation. More importantly, we see that it is not significant in both models, indicating that the effect is underpowered. 

| Digit Letter Span Model | Triangles Model |
|-------------------------|-----------------|
| ![Screenshot 2025-06-01 at 10 02 37 PM](https://github.com/user-attachments/assets/3fedf5d1-9432-4868-9940-747a76e7c9f7) | ![Screenshot 2025-06-01 at 10 02 55 PM](https://github.com/user-attachments/assets/564a3793-2552-4a90-aad9-6f97ee712211) |

## Univariate Effect Size
We can follow this up by calculating an effect size for KBB_DD_Status. There is some controversy in doing this, however we are going to use the `t_to_eta2()` function from the 'effectsize' package to calculate it. This function takes test statistics and converts them into partial eta squared. 

```
# Check what the 'effect size' of the data is
t_to_eta2(-1.767, 111.8100)
t_to_eta2(-1.41, 109.0328)
``` 

From the output below, we can see that the effect size looks pretty weak. 

| Univariate Model Fixed Effect Partial Eta Square |
|--------------------------------------------------|
| ![Screenshot 2025-06-01 at 10 11 12 PM](https://github.com/user-attachments/assets/4aee4ed3-48f4-46e2-a878-8a200a0f3568) |

## Power Analysis
A more informative approach is to run a power analysis on the fixed effect instead. This tells you if your predictor is underpowered or not. We can use the `powerSim()` function from the 'simr' package to calculate the power. We then specify which fixed effect from the model we are interested in knowing the power of and then we specify what test to run. We will use a t-test since that was the test statistic used in the univariate model. By default, the function will run 1,000 simulations. 

```
# Power analysis
powerSim(uni_mod1, test = fixed("KBB_DD_Status", "t"))
powerSim(uni_mod2, test = fixed("KBB_DD_Status", "t"))
```

Not surprisingly, the power analyses confirmed that the fixed effect was underpowered for predicting both digit letter span (41.30%) and triangles (28.60%).

| KBB_DD_Status Power for Digit Letter Span | KBB_DD_Status Power for Triangles |
|-------------------------------------------|-----------------------------------|
| ![Screenshot 2025-06-01 at 10 16 33 PM](https://github.com/user-attachments/assets/abe00db8-aaec-4bad-b1e2-f6b44c32d3a6) |  ![Screenshot 2025-06-01 at 10 16 54 PM](https://github.com/user-attachments/assets/958a9fe3-8540-4422-b4c5-f1c119bc66a9) |

# Part 2: Bayesian Multivariate Mixed Models
This next section is going to cover running multivariate mixed models using the bayesian approach. We are starting with this model because it is able to produce the most accurate outputs. We can do this in R by using the `MCMCglmm()` function from the 'MCMCglmm' package. Overall this approach is the best approach in obtaining the correct estimates of the fixed effects, detailed information about the modeled variance and covariance structure of the random effects, both for the G-structure (random intercepts variance) and the R-structure (residual error variance). To start we need to create the following object named 'prior_bi'. This is a list that contains matrices which specify the variance and covariance of the G and R structures. This needs to be created or the model will not run. 

```
# 1. Create the prior_bi object
prior_bi <- list(
  R = list(V  = diag(2), nu = 2),
  G = list(
    G1 = list(V = diag(2), nu = 2),
    G2 = list(V = diag(2), nu = 2)
  )
)
```
| Inside of `priori_b`|
|---------------------|
| ![Screenshot 2025-05-31 at 6 57 28 PM](https://github.com/user-attachments/assets/188011c0-2d5a-4c60-8e61-fca4c39284b0) |


## Running the Multivariate Model
The model below will produce an output with a lot of information. It will produce the output for the **G-structure** (there are as many as the number of random intercept specifications in the model), **R-structure**, and the **fixed effects**. Basically, the G-structures tell you about the variance of the variables that were set as random in the model. So in our case, we will set children and households as random effects and give them random intercepts. The variance of the outcome attributed to the variance of the intercepts (individual and cluster level) will be provided for each outcome, along with the covariance of the intercepts. Additionally, the R-structure will produce the variance that was not explained by the model for both outcomes. 
   
Let's begin with some descriptive first:
```
var(dat$digitLetterSpan) 
var(dat$trianglesScore)
```
Below is the variance of both of our outcomes- this will become important in the model output portion. 

| Variance of the Outcome |
|-------------------------|
| ![Screenshot 2025-06-01 at 6 30 34 PM](https://github.com/user-attachments/assets/8930bb0f-15c2-4154-870c-9677299b8eaf) |


Below we specify the model and there is a lot to cover to make sense of what we are doing. 
- `fixed  = cbind(digitLetterSpan, trianglesScore) ~ trait + trait:KBB_DD_Status - 1`: This line is where we specify our outcome and our fixed effect. By placing both of our outcome variables in `cbind()`, we are basically telling the function that we will be modeling both outcomes simultaneously. 
- `random = ~ us(trait):childID + us(trait):houseID,`: This line is where we specify what variables in the model we want to function as random effects. This code will give childID and houseID random intercepts.
- `rcov = ~ us(trait):units,`: This line of code will model the R-structure
- `family = c("gaussian", "gaussian"),`: Here we specify the distribution of the outcome. The `MCMCglmm` function is awesome because it has glmm in the name, indicating that it can model outcomes that are not normally distributed.

```
# 2. Convert to base data.frame
dat <- as.data.frame(dat)

# 3. Fit MCMCglmm with the entire fixed formula on one line
m_mcmc <- MCMCglmm(
  fixed  = cbind(digitLetterSpan, trianglesScore) ~ trait + trait:KBB_DD_Status - 1,
  random = ~ us(trait):childID + us(trait):houseID,
  rcov   = ~ us(trait):units,
  family = c("gaussian", "gaussian"),
  data   = dat,
  prior  = prior_bi,
  nitt   = 13000,
  burnin = 3000,
  thin   = 10
)

summary(m_mcmc)
```
## Interpreting the Output

| Summary Output |
|----------------|
| ![Screenshot 2025-06-01 at 10 52 40 PM](https://github.com/user-attachments/assets/eb8e4f68-6c2f-4951-bccf-033967bc878c) |

The summary output is extensive, but we are going to break down and interpret each part. 

**Child Level Random Effects ((G- Structure 1)**
- 13.884 = represents the variance of the child level intercepts for digit letter span
- 7.563 = represents the variance of the child level intercepts for triangles
- 4.864 = represents the covariance of the child level intercepts between digit letter span and triangles
- Note: The variance of 13.884 for digit letter span is pretty large, this indicates that there are a lot of children in the sample whose performance in this task varies widely- especially when compared to triangles (7.563). HOWEVER, the variance of digit letter span overall is much larger than triangles, so this is likely not a fair comparison unless the variables were first standardized. 

**Household Level Random Effects (G- Structure 2)**
- 2.250 = represents the variance of the household intercepts for digit letter span
- 1.885= represents the variance of the household intercepts for triangles
- 1.086 = represents the covariance between digit letter span and triangles household intercepts

**Residual Variance (R- Structure)**
- 24.44 = represents the variance of the outcome digit letter span that was unable to be explained by the fixed effects and random effects in the model
- 14.84 = represents the variance of the outcome triangles that was failed to be explained by the fixed effects and the random effects in the model
- 15.31 = represents that there is a correlation between the errors
- Note: The higher residual variance for digit letter span (24.44) than triangles (14.84) could indicate that there was more noise in that data or that it requires additional predictors that are missing in the model. But again, since the variance is different between tasks this is probably not a fair comparison. 
 
**Fixed effects**
- 9.7898 = represents the y-intercept (the mean) of digit letter span for when the predictor KBB_DD_status = 0, therefore this is the expected mean performance of children in the sample without DD. 
- 7.4453 = represents the y-intercept (the mean) of triangles for when the predictor KBB_DD_status = 0, therefore this is the expected mean performance of children in the sample without DD>
- -2.1016 = represents the effect of DD status (aka KBB_DD_status = 1) on digit letter span. This estimate is not significant, therefore we can just assume it to be 0. 
- -1.4016 = represents the effect of DD status (aka KBB_DD_status = 1) on triangles. This estimate is not significant, therefore we can just assume it to be 0. 

**Partitioning the variance of the outcome**
- Letter Digit Span: The original variance of this outcome as shown above is 40.03365
    - This variance was split into the influence of child (12.765), household (1.230), and residual (25.07). Thus if we add these together we get 13.884 + 2.250 + 24.44 = 40.574. This tells us that variance wise the fixed effect after controlling for the random effects is explaining literally nothing. 
- Triangles: The original variance of this outcome as shown above is 24.12887
    - This variance was split into the influence of child (8.821), household (1.025), and residual (17.25). Thus if we add these together we get 7.563 + 1.885 + 14.84 = 24.288. Just like above, this is telling us that the fixed effect after controlling for the random effects is explaining nothing.

## Limitations
Unfortunately, while the model output is **rich** with information, it fails to provide us with any type of power for the fixed effects. Additionally, functions from 'simr' does not work with this type of model. Therefore, the next best approach is to try to emulate this using `lmer()`.

# Part 3: Multivariate Mixed Models Through `lmer()`
Okay so this approach by far is inferior to the approach we covered in part 2. However, the major pro of using lmer is that it is much easier to set up, runs faster, and we can use this information to 1) calculate power for the fixed effects and 2) determine the sample size needed to have 80% power to detect an effect.

First we start by taking our dataset that was in wide format and converting it to long. 
```
# Convert data to long format
dat_long <- dat %>%
  pivot_longer(cols = c(digitLetterSpan, trianglesScore),
               names_to = "Task",
               values_to = "Score") %>%
  as.data.frame()
```
## Running the Multivariate Model
Below we will be specifying a multivariate model using the `lmer()` approach. We start by predicting the outcome `Score`, which is a variable that contains scores from both digit letter span and triangles, from Task, which tells the model if that score is from one task or the other, and KBB_DD_Status which is our predictor of interest. Additionally, we have an interaction between the two predictors- this step is required for the model to run as multivariate. Next, we specify our random effects which are child and houseID. We must specify childID as a random effect since the long dataset contains two observations for each child, introducing dependencies in the outcome. Lastly, we are modeling using the "bobyqa" optimizer rather than default because it handle complicated models better, improving the chances of converging without issues. 

```
# Run the lme4 model
m_lmer <- lmer(Score ~ Task * KBB_DD_Status + (1|childID) + (1|houseID), data = dat_long,
               control = lmerControl(optimizer = "bobyqa"))

# model output
summary(m_lmer)
```
## Interpreting the Output
To quickly note, the model below is expressing factors that are dummy coded- this is important because it contextualizes how to interpret the estimates. KBB_DD_Status was dummy coded to show the effect of having DD (DD = 1) and Task was automatically dummy coded by R to show the effect of triangles on digit letter span, basically their mean difference (triangles = 1). 

| Summary Output |
|----------------|
| ![Screenshot 2025-06-01 at 11 15 32 PM](https://github.com/user-attachments/assets/97e9169c-29be-4cb5-a4e9-6a0148a35cf8) | 

**Random Effects**:
- 18.403 = represents the variance of the random intercepts for children on a composite performance of digit letter span and triangles
- 2.589 = represents the variance of the random intercepts for households on a composite performance of digit letter span and triangles
- 10.606 = represents the variance of the level-1 residuals, what was not explained in the model after accounting for the fixed effects and the random effects.

**Fixed Effects**:
- 9.7353 = represents the y-intercept which is the expected performance of digit letter span for someone who does not have DD
- -2.3029 = represents the mean difference between triangles and digit letter span, with on average children performing 2.30 worse on triangles than digit letter span. However, since these scores were not standardized the mean difference is not very meaningful
- -1.9824 = represents our main interest, which is the effect of being in the DD group. This is saying that on average children with DD are expected to perform 1.9824 points worse on both tasks compared to nonDD children. However, this estimate is not significant so we will say there is no group difference.
- 0.6398 = is tricky because most people ignore the interaction estimate and look to see if the p-value associated with it is significant. However, what this estimate is telling us is the difference in performance between digit letter span and triangles for DD children only. This tells us that DD children perform 0.6398 points better on triangles than digit letter span- however it is not significant so we will interpret it as 0. 

## Comparing the fixed effects between the bayesian and `lmer()` multivariate models
At first glance, the fixed effects look completely different between models. But in actuality, they are very similar! Which is a good thing since it shows we are modeling the outcomes correctly. The 'MCMCglmm' provided the following estimates for the fixed effects:
- 9.7898 = mean performance for digit letter span
- 7.4453 = mean performance for triangles
- -2.1016 = non significant effect of being DD on digit and letter span
- -1.4016 = non significant effect of being DD on triangles

For `lmer()` we can reproduce the same estimates:
- 9.7353 = mean performance for digit letter span for someone that has no DD
- 9.7353 - 2.3029 (plus triangle effect) = 7.4324 = mean performance for triangles for someone that has no DD
- -1.9824 = the effect of being DD for digit and letter span
- -1.9824 + 0.6398 (plus triangle effect) = -1.3426 = the effect of being DD for triangles

Therefore, we can see with a little bit of algebra and a good understanding of dummy coding + interpreting the y-intercept, we are able to achieve very similar fixed effect estimates across models. 

## Limitations
The main limitations to using `lmer()` is that we do not get a rich output like we would for `MCMCglmm()`. For example, we are unable to see how the random effects are able to differentially affect both outcomes and then from those intercepts, see how they correlate. Same for the residual errors, we are unable to know how much variance is left unexplained for the outcomes separately nor how the residuals correlate. 

## Pros
We can estimate effect sizes and power from this approach, which are about to do now.

## Multivariate Effect Size 
We will use the same function as we have for the univariate models to calculate an effect size of the KBB_DD_Status fixed effect.

```
# Check what the 'effect size' of the data is
t_to_eta2(-1.878, 154.1932)
```

Unfortunately, the effect size is still very small, just the same as it was for the univariate models. 

| Multivariate Model Fixed Effect Partial Eta Square |
|----------------------------------------------------|
|![Screenshot 2025-06-01 at 11 41 11 PM](https://github.com/user-attachments/assets/cbb40e7a-6e84-409b-80f0-b3680e038f07)|

## Power Analysis
Just like before, we are going to run a power analysis using the `powerSim()` function. We will specify we want to calculate the current power of 'KBB_DD_Status' and for the test to be done using t-tests. Additionally, 1000 simulations will be used as default. 

```
# Identify the power of our fixed effect
powerSim(m_lmer, test = fixed("KBB_DD_Status", "t"))

```

Here is where we clearly see the benefits of using multivariate models! Notice that the power for our fixed effect in this case is 47.20%, which is underpowered but it is much higher than the univariate model for digit letter span (41.30%) and triangles (28.60%). 

| KBB_DD_Status Power for Digit Letter Span and Triangles |
|---------------------------------------------------------|
| ![Screenshot 2025-06-01 at 11 45 38 PM](https://github.com/user-attachments/assets/8dff29b1-3512-4ec3-b57b-9316b271eb8a) |

# Part 4: How many subjects are needed to have 80% Power? Univariate vs Multivariate
This part is where things begin to suck. First lets discuss what the purpose of the `extend()` function is. It's job is to generate a new dataset, a larger dataset, where the integrity of the original dataset is maintained in this more powerful form. What does that mean? This means that estimates of the fixed effects remain similar, that the variance of the random effects remain similar, and that observations keep their same nested structure. In terms of predictors, that the proportion of cases with level of this predictor or that predictor remain similar, that the average number of observations nested within the cluster remains similar (unless this was the aspect that wanted to be manipulated to increase power).

Here we will start by investigating the original data and model structure for the univariate models and compare it to their larger data counterpart. We start by using the `extend()` function to generate a new model created from a larger simulated dataset. We are interested in that data, so we will use the `getData()` function to extract it. Afterwards, we will run the same model we did for the original one on this larger dataset and compare the estimates between models. 



```
# Simulate a dataset with a larger cluster sample size
extend_uni1_mod <- extend(uni_mod1, along = "houseID_num", n = 300)
extend_uni2_mod <- extend(uni_mod2, along = "houseID_num", n = 300)

# See what it is doing to the data
uni1_sim_dat <- getData(extend_uni1_mod)
uni2_sim_dat <- getData(extend_uni2_mod)

# Run the model on this extended dataset (univariate only)
uni_mod1_extended <- lmer(digitLetterSpan ~ KBB_DD_Status + (1|houseID_num), data = uni1_sim_dat)
uni_mod2_extended <- lmer(trianglesScore ~ KBB_DD_Status + (1|houseID_num), data = uni2_sim_dat)

# Obtain their summaries
summary(uni_mod1)
summary(uni_mod1_extended)
summary(uni_mod2)
summary(uni_mod2_extended)
```
**Takeaway**:
- **random effects**: The variance and standard deviation of the random effects is similar between models
- **fixed effects**: The fixed effects estimates are similar between models
- **correlation of fixed effects**: Is also maintained between models
- **number of clusters and observations**: Notice that the ratio of observations to clusters is the same (300/50 *118 = 708)
- Not shown in the model but the proportion of KBB cases in the original data and in the simulated data is identical!

| Original digitLetterSpan Mixed Model Output | Simulated Data digitLetterSpan Mixed Model Output |
|---------------------------------------------|---------------------------------------------------|
| ![Screenshot 2025-06-02 at 3 49 44 AM](https://github.com/user-attachments/assets/f1f2070c-3f1f-4137-b10b-abf4fdd33e04) | ![Screenshot 2025-06-02 at 3 50 05 AM](https://github.com/user-attachments/assets/421f6809-45f8-4b9b-b425-965c0fc757f0) |

Same is seen for the second univariate model and its larget simulated data counterpart. 

| Original triangles Mixed Model Output | Simulated Data triangles Mixed Model Output |
|---------------------------------------|---------------------------------------------|
| ![Screenshot 2025-06-02 at 3 57 42 AM](https://github.com/user-attachments/assets/3b222bd2-9354-416c-893a-6b192210e917) | ![Screenshot 2025-06-02 at 3 58 02 AM](https://github.com/user-attachments/assets/0d8f925b-89ab-4227-a30b-9ca49d87b13b)|

## `extend()` fails with the multivariate model
There is a huge issue where if the same code is used on the multivariate model, the simulated data fails to keep the same structural integrity as the original. We can see this clearly in the model outputs below.

```
# Simulate a dataset with a larger cluster sample size
extend_mul_mod <- extend(m_lmer, along = "houseID", n = 300)

# See what it is doing to the data
mul_sim_dat <- getData(extend_mul_mod)

# Run the model on this extended dataset (univariate only)
mul_mod_extended <-  lmer(Score ~ Task * KBB_DD_Status + (1|childID) + (1|houseID), data = mul_sim_dat,
                          control = lmerControl(optimizer = "bobyqa"))

# Obtain their summaries
summary(m_lmer)
summary(mul_mod_extended)
```
**Takeaway**
- Something very interesting and **annoying** is being displayed below and that is the obvious mismatch in the variance of the random effects between the models. The original variance of the household random intercepts changes from 1.609 to 0, which basically means it gets dropped from the new model. This means that the variance of the outcome is not being partitioned correctly, which then causes issues with how the fixed effects are generated and tested. Also notice that the correlation of the fixed effects are also all over the place, indicating that the nature of the predictors themselves have changed.
- Additionally there is another major problem and that is that `extend()` did not keep the same hierarchical structure when it increased the number of clusters in the data. We see that while the number of households and the number of observations are correct, the number of children within the household is **incorrect**, it should be 708 not 118. This is actually the biggest crux and needs to be resolved or else we will never get the correct power values for the fixed effects, even if we forced the random and fixed effects estimates to be identical to the original multivariate model 

| Original Multivariate Model | Simulated Multivariate Model |
|-----------------------------|------------------------------|
| ![Screenshot 2025-06-02 at 4 03 22 AM](https://github.com/user-attachments/assets/4eabeb4f-b03c-4682-a2c7-0c28604b2952) | ![Screenshot 2025-06-02 at 4 03 45 AM](https://github.com/user-attachments/assets/08e6ff11-0846-4cdb-a1d9-4a4184b202a6) |

## Tedious Semi-Accurate Solution: For the Multivariate model, we need to manually generate our own larger dataset
As we saw above the `extend()` function is not improving our sample size correctly by not increasing the number of children in the sample, instead increasing each child's number of observations, which is wrong. To the best of my knowledge, there really is no quick and easy fix or function that we can use to address this. Instead, we will literally have to generate a dataset manually that follows the same hierarchical structure. We need to try and make it as accurate as we can, and then we can use functions to override the estimates of the model to make it more accurate, nonetheless- this is not the best approach, far from it, but it is the best that we can do now with the tools at our disposal. 

We need to first go back and understand the data structure of our original data so then we can take that information to program a new one. These are important aspects of our data to be aware of
- There are 50 clusters, 118 children and each child has two observations (236).
- ~ 38% of children in the data have a DD status
- We see that there are 1-4 children in a household, and the proportions of these children are in the table below
- That the standard deviation of the random intercepts of household is 1.609
- That the standard deviation of the random intercepts of children is 4.290
- That the standard deviation of the error is 3.257
- That the fixed effect for the y-intercept is 9.7353 (SE= 0.6773)
- That the fixed effect for triangles is -2.3029 (SE= 0.5354)
- That the fixed effect for DD status is 1.9824 (SE = 1.0555)
- That the fixed effect for Triangle and DD Status interaction is 0.6398 (SE= 0.8768)

| Num of Children in Household | Prop of Households |
|------------------------------|--------------------|
| 1 | 0.26  | 
| 2 | 0.26  |
| 3 | 0.34  |
| 4 | 0.14  |

With this knowledge we can start to create a dataset that closely contains this same structure as the original dataset. Additionally we will soft code several aspect to make it compatible with changes to the cluster sample size. We first start by setting up our parameters. This will include our desires cluster sample size (300), the number of children we expect per household (2.36), the number of children we expect total in our data (300 $`\times`$ 2.36 = 708) the total number of observations for each child (2) and the total number of observations in the data (2 $`\times`$ 708 = 1,416). 

```
# Step 1: Define parameters
n_households <- 300
orig_children_per_house <- 118 / 50  # 2.36 children per household
n_children <- round(n_households * orig_children_per_house)  # 472
n_rows <- n_children * 2  # 236 observations
```
Now here gets tricky because we need the average proportion of children across households to match that our initial data, which is that proportion table right above. So what we do is take our cluster size and then multiply it by the proportions corresponding to the number of children in a household, which after rounding will produce frequencies our counts that add up to the cluster size- if not the code underneath it forces it to. 

```
# Step 2: Define proportions for household structure
children_per_house_prop <- c(0.26, 0.26, 0.34, 0.14)  # 1, 2, 3, 4 children
n_per_category <- round(n_households * children_per_house_prop)
if (sum(n_per_category) != n_households) {
  n_per_category[4] <- n_per_category[4] + (n_households - sum(n_per_category))
}
```

Below we start to create our dataset, we start with a simple dataset of two variables and 300 observations. This represents all unique house ID numbers and the number of children that will be nested within that household. In the new dataset, we are basically repeating unique house ID, each one by an element corresponding value, which are the values within 'children_category'm, therefore this extends the data and gives each household ID the correct number of rows which will later represent children data. Additionally, a child_ID is created from this as a result and there are two identical child_IDs in the data since each child will have two observations, which are scores on digitletterspan and triangles. 

```
# Step 3: Create dataset
households_new <- data.frame(
  houseID_num = 1:n_households,
  children_category = rep(1:4, times = n_per_category)
)
new_data <- data.frame(
  houseID_num = rep(households_new$houseID_num, times = households_new$children_category * 2),
  childID = paste0("C", rep(1:n_children, each = 2)),
  Task = factor(rep(c("digitLetterSpan", "trianglesScore"), times = n_children))
)
```

This is the first part of the data creation part where we might run into errors, and it is how we assign DD status to each child. We know that the prevalence of DD is ~38%, but we did not get into the specifics of where these children, such as, if there are households where all children have DD vs not, or only children from large families have DD or do not or some other odd combination. Instead for simplicity, we will assume that all household sizes have the proportion of DD children as the overall average from the original data. So in the code below ~38% of the 78 children living in a one child household, ~38% of the 78 children living in a two child household, ~38% of the 102 children in a three child household, and ~38% of the 42 children living in a four child household have all been given DD. Will this not produce the same variable structure as the original? Probably, but it's the best we can do for now until we find a better way in the future or confirm this approach is not problematic. 
 

```
# Step 4: Assign KBB_DD_Status using proportions
set.seed(123)
kbb_1_prop <- 0.373  # Proportion of households with KBB_DD_Status = 1
n_house_kbb_1 <- round(n_households * kbb_1_prop)  # ~112
n_house_kbb_0 <- n_households - n_house_kbb_1  # ~188
kbb_1_per_category <- round(n_per_category * kbb_1_prop)
if (sum(kbb_1_per_category) != n_house_kbb_1) {
  kbb_1_per_category[4] <- kbb_1_per_category[4] + (n_house_kbb_1 - sum(kbb_1_per_category))
}

# Introducing KBB_DD_Status into the dataset
house_kbb_status <- unlist(mapply(function(n, k) c(rep(1, k), rep(0, n - k)), n_per_category, kbb_1_per_category))
house_status_df <- data.frame(houseID_num = 1:n_households, KBB_DD_Status = house_kbb_status)
new_data <- new_data %>% left_join(house_status_df, by = "houseID_num")
```

Next we generate the distribution of our random effects and we introduce them into the data. We do this by creating two separate datasets, where each household has a single effect that corresponds to them (std = 1.609) and the same is then done for child with random intercepts have a standard deviation of 4.290. After these values are created they are integrated into the main dataset `new_data`. 

```
# Step 5: Generate random effects
house_effects <- data.frame(
  houseID_num = 1:n_households,
  house_effect = rnorm(n_households, mean = 0, sd = 1.609)
)
child_effects <- data.frame(
  childID = paste0("C", 1:n_children),
  child_effect = rnorm(n_children, mean = 0, sd = 4.290)
)
new_data <- new_data %>%
  left_join(house_effects, by = "houseID_num") %>%
  left_join(child_effects, by = "childID")
```

Below we can see that for households 26, 27, 28, and 29, that each one has one child, while households 79 and 80 have two children. The house effect is constant within households but notice that the child effect is only constant within the child and varies in houses where there are more than one child present.

| Our Data So Far |
|-----------------|
| ![Screenshot 2025-06-02 at 9 41 01 PM](https://github.com/user-attachments/assets/a650d585-d4f7-4982-8f79-3feaeaf29dff) |

Finally, here we use our information from our fixed effects + the house effect + the child individual effect + error that is normally distributed with a standard deviation of 3.257. Thus this finalizes our dataset which contains the predictors of interest, the random effects that we care for, and an outcome which is comprised of the influence from all of these effects plus error. 

```
# Step 6: Generate Score
mul_sim_dat <- new_data %>%
  mutate(
    fixed_effect = case_when(
      Task == "digitLetterSpan" & KBB_DD_Status == 0 ~ 9.7353,
      Task == "digitLetterSpan" & KBB_DD_Status == 1 ~ 9.7353 - 1.9824,
      Task == "trianglesScore" & KBB_DD_Status == 0 ~ 9.7353 - 2.3029,
      Task == "trianglesScore" & KBB_DD_Status == 1 ~ 9.7353 - 2.3029 - 1.9824 + 0.6398
    ),
    Score = fixed_effect + house_effect + child_effect + rnorm(n_rows, mean = 0, sd = 3.257)
  )
```

Now after this is all set and done let's compare the data structure, the random effects, and the fixed effects between the original model with 50 clusters and this simulated data with 300 clusters. Here we see something very interesting, that for the most part, the estimates between the models are the same! Therefore this gives evidence that can correctly simulate the data but its tedious and there are some major limitations!


| Original Multivariate Model | Manually Simulated Multivariate Model |
|-----------------------------|---------------------------------------|
| ![Screenshot 2025-06-02 at 4 03 22 AM](https://github.com/user-attachments/assets/4eabeb4f-b03c-4682-a2c7-0c28604b2952) | ![Screenshot 2025-06-02 at 9 51 51 PM](https://github.com/user-attachments/assets/3ca8e415-b6c5-42e0-a469-9aeddee14302) |

## Limitations
We have increased confidence that what we did above was correct based on the produced model estimates- however, we are about to find out that this is very likely not the correct way to simulate this type of data, and that this approach fails the smaller the cluster the sample size we specify is. Below we will be testing just that, we will generate new data by changing the `n_households` parameters to 50, 100, 150, 200, 250, and 300. From these models we will report their model output plus the power of the fixed effect.

From the outputs below, we can see something **annoying**, and that is that the produces random and fixed effects deviate quite a bit from what we initially attempted to program. There are some cases where the variance of the random intercepts for household is literally 0, showcasing that it completely violated what we intended. This has pretty steep consequences which become evident in the power outcomes. The power for the fixed models varies greatly and does not follow a cohesive order, instead it goes up and down and back up even though what we would expect is for power to increase with and increase in sample size. 

What is occurring is a consequence of **sampling error**. In generating our data, we introduce the effects from a normal distribution curve with a standard deviation that is equal to the standard deviations of the original model. The issue is we are doing this three types, one for each random intercept plus sigma, which can causes cases where that anticipated structured is not captured at all in the variance of the outcome. Thus, we produce models that do not have the data structure we require to produce reliable power values, which is then represented with the variation in power across model in an incoherent way. 

| Manually Simulated Data Model Output (cluster = 50) | Corresponding Fixed Effect Power |
|-----------------------------------------------------|----------------------------------|
| ![Screenshot 2025-06-02 at 10 39 05 PM](https://github.com/user-attachments/assets/123f7281-9626-4994-858f-18caf1f22955) | ![Screenshot 2025-06-02 at 10 39 27 PM](https://github.com/user-attachments/assets/85998763-0647-4afe-b1b4-2c73acd66e08) |

| Manually Simulated Data Model Output (cluster = 100) | Corresponding Fixed Effect Power |
|-----------------------------------------------------|----------------------------------|
| ![Screenshot 2025-06-02 at 10 33 36 PM](https://github.com/user-attachments/assets/6afb3a6f-2be4-4edd-ae18-85b5bc944cba)| ![Screenshot 2025-06-02 at 10 34 51 PM](https://github.com/user-attachments/assets/b1f680fd-6159-406e-b2db-49d8d19968af) |


| Manually Simulated Data Model Output (cluster = 150) | Corresponding Fixed Effect Power |
|-----------------------------------------------------|----------------------------------|
| ![Screenshot 2025-06-02 at 10 30 08 PM](https://github.com/user-attachments/assets/7f2d9325-7f21-4d1f-8ffd-2d825f1c3dae) |  ![Screenshot 2025-06-02 at 10 31 08 PM](https://github.com/user-attachments/assets/0f6c835f-0781-405e-95bb-83baff609da9)  |

| Manually Simulated Data Model Output (cluster = 200) | Corresponding Fixed Effect Power |
|-----------------------------------------------------|----------------------------------|
| ![Screenshot 2025-06-02 at 10 28 24 PM](https://github.com/user-attachments/assets/7dd1f023-bdbc-4341-863c-8847ae5d6087) | ![Screenshot 2025-06-02 at 10 29 12 PM](https://github.com/user-attachments/assets/710d59d5-2f00-4db8-ade7-c9595863c72c) |

| Manually Simulated Data Model Output (cluster = 250) | Corresponding Fixed Effect Power |
|-----------------------------------------------------|----------------------------------|
| ![Screenshot 2025-06-02 at 10 12 44 PM](https://github.com/user-attachments/assets/654c4e4b-95e9-4946-bcb8-81cad0e0c884) | ![Screenshot 2025-06-02 at 10 13 06 PM](https://github.com/user-attachments/assets/71a6f5fd-d960-4642-9022-b4548b07fcf3) |

| Manually Simulated Data Model Output (cluster = 300) | Corresponding Fixed Effect Power |
|-----------------------------------------------------|----------------------------------|
| ![Screenshot 2025-06-02 at 9 51 51 PM](https://github.com/user-attachments/assets/3ca8e415-b6c5-42e0-a469-9aeddee14302)  | ![Screenshot 2025-06-02 at 10 10 03 PM](https://github.com/user-attachments/assets/bbed74b1-7b56-474f-b4b5-45a828c951b3) |

## A trick up our sleeve
As we can see from above, relying only on our understanding of generating data is not enough, and this is a large consequence of sampling error. Fortunately, we have tools that can help us address this, by literally overwritting the estimated parameters with functions that are include in 'simr'. The `fixef()` function will allow us to change any fixed effect we want, `VarCorr()` allows us to change the random intercepts and `sigma()` let's us change our residual variance. We will do this for all the models from above (not include n=300 since it is already very overpowered)

Below we are overwriting the parameters to match those of the original model with a cluster sample of 50. And as we can see, by doing this each model produce contains the same random and fixed effects as the original model, we can see that all models contain the appropriate ratio of cluster, children and observation counts, and that the power values increase as cluster sample size increases as anticipated. 

```
# Step 8: Override parameters
fixef(corrected_model)["(Intercept)"] <- 9.7353
fixef(corrected_model)["TasktrianglesScore"] <- -2.3029
fixef(corrected_model)["KBB_DD_Status"] <- -1.9824
fixef(corrected_model)["TasktrianglesScore:KBB_DD_Status"] <- 0.6398
VarCorr(corrected_model)$childID[1,1] <- 18.403
VarCorr(corrected_model)$houseID_num[1,1] <- 2.589
sigma(corrected_model) <- 3.257

# model output
summary(corrected_model)
powerSim(corrected_model, test = fixed("KBB_DD_Status", "t"))

```



| Overwritten Estimates Model Output (cluster = 50) | Corresponding Fixed Effect Power |
|----------------------------------------------------|----------------------------------|
|  ![Screenshot 2025-06-02 at 10 40 27 PM](https://github.com/user-attachments/assets/23974200-fefd-4844-bac1-8a3589e525f1) | ![Screenshot 2025-06-02 at 10 40 46 PM](https://github.com/user-attachments/assets/2357afbc-a5cf-4499-bed8-519147287986) | 

| Overwritten Estimates Model Output (cluster = 100) | Corresponding Fixed Effect Power |
|----------------------------------------------------|----------------------------------|
| ![Screenshot 2025-06-02 at 10 35 41 PM](https://github.com/user-attachments/assets/65068afc-6836-444d-9f10-fa317ff8e699) | ![Screenshot 2025-06-02 at 10 36 02 PM](https://github.com/user-attachments/assets/22537315-26db-4c12-9ba6-73b1d9160f39) |


| Overwritten Estimates Model Output (cluster = 150) | Corresponding Fixed Effect Power |
|----------------------------------------------------|----------------------------------|
| ![Screenshot 2025-06-02 at 10 31 53 PM](https://github.com/user-attachments/assets/f365f0a6-090b-466c-8711-551046175cee)| ![Screenshot 2025-06-02 at 10 32 16 PM](https://github.com/user-attachments/assets/3c1c1753-9184-4740-ba03-46c2289c2038) |


| Overwritten Estimates Model Output (cluster = 200) | Corresponding Fixed Effect Power |
|----------------------------------------------------|----------------------------------|
| ![Screenshot 2025-06-02 at 10 24 55 PM](https://github.com/user-attachments/assets/e51f3f13-d2ca-4ede-8831-93f88e14e346) | ![Screenshot 2025-06-02 at 10 24 36 PM](https://github.com/user-attachments/assets/3526c554-7d17-413f-9487-f35da66f462f) |


| Overwritten Estimates Model Output (cluster = 250) | Corresponding Fixed Effect Power |
|----------------------------------------------------|----------------------------------|
| ![Screenshot 2025-06-02 at 10 18 34 PM](https://github.com/user-attachments/assets/42807830-227b-4497-a061-3c5b65a2b26b) | ![Screenshot 2025-06-02 at 10 18 55 PM](https://github.com/user-attachments/assets/b664e368-4ae8-4d07-88d9-bb72171d9181) |

## Comparing Power Univariate vs Multivariate Approach
Now that we have finished with verifying the data structure of the simulated data for the multivariate model, we can now compare these power values for the fixed effect at different cluster sample sizes to the univariate approach.

```
# Generate a powercurve
uni1_pc <- powerCurve(extend_uni1_mod,  test = fixed("KBB_DD_Status", "t"), along = "houseID_num", breaks = c(50, 100, 150, 200, 250, 300), nsim = 1000)
uni2_pc <- powerCurve(extend_uni2_mod,  test = fixed("KBB_DD_Status", "t"), along = "houseID_num", breaks = c(50, 100, 150, 200, 250, 300), nsim = 1000)

# Plot the power curves
plot(uni1_pc)
plot(uni2_pc)
```

**Conclusion**: It seems that the multivariate model approach in this example is performing as well as the univariate approach for digitletterspan, however, this is still good because it means that it makes Triangles analyzable with a smaller sample size- thus providing a benefit. 

| DigitLetterSpan Outcome Model | Triangles Outcome Model |
|-------------------------------|-------------------------|
| <img width="616" alt="Screenshot 2025-06-02 at 11 00 36 PM" src="https://github.com/user-attachments/assets/1c2f7060-9f54-4955-8a4e-977a9b01035a" /> |  <img width="644" alt="Screenshot 2025-06-02 at 11 01 13 PM" src="https://github.com/user-attachments/assets/2f963e1c-41b2-4d5a-8ad4-e5bdcc0e3f5f" /> |




