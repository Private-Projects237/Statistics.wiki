# Overview
This wikipage will cover very specific examples that involve using logistic regression in nested data. This is to simulate an analysis where subjects engage in a task that contains multiple trials, in which correct trials have a value of 1 and incorrect trials have a value of 0. Typically for these types of models, we would use the `glmer()` function from the 'lmer' package. However, we would also like to expand on these models to include elements of structural equation modeling, to run even fancier stats. The examples below will increase in complexity and it will make comparisons between `glmer()` outputs and outputs from lavaan functions.

# Example 1: Anxiety Predicting Cognitive Performance (Binary)

### Generating the data
We start by generating data for 20 participants, where each subject will have 30 trials that correspond to their performance (1 = correct; 0 = incorrect) on a cognitive task (ex: GnG). We can then specify what we want the effect of Anxiety to be on performance plus add some variability to represent differences in baseline performance across the subjects. With these specifications, we can generate a logit value for each participant, which is a numeric value that ranges from negative infinity to positive infinity, from a linear combination of **anxiety** and **baseline performance difference**, where if we use the **inverse logistic distribution** on it (aka through `plogis()` that we can convert into a probability. With this probability, we can generate a vector of 0's and 1's from a binomial distribution that matches the probability. Thus, our simulated outcome will be a column of 0's and 1's that have the effects of anxiety and subject skill level already embedded within it- very cool stuff. 

```
# Load in packages
library(tidyverse)

# Set seed
set.seed(123)

# Simulate data for 20 participants, 30 trials each
n_participants <- 20
n_trials <- 30
anxiety_effect <- - 0.03 # fixed effect
participant_effect <- 0.5 # random effect

# Simulate data
data <- data.frame(
  ID = rep(1:n_participants, each = n_trials),
  Trial = rep(1:n_trials, times = n_participants)
) %>%
  group_by(ID) %>%
  mutate(
    # Fixed anxiety per participant (baseline measure, clamped to 0-100)
    Anxiety = pmax(0, pmin(100, rnorm(1, mean = 50, sd = 15))),  # Same for all trials
    
    # Participant random intercept (baseline accuracy)
    Participant_Effect = rnorm(1, mean = 0, sd = participant_effect), # random effect
    
    # Trial-level probability of being correct (logistic model)
    Logit_Prob = 0.5 + Participant_Effect + anxiety_effect * Anxiety, 
    Prob = plogis(Logit_Prob),  # Convert to probability [0, 1]
    Correct = rbinom(n(), size = 1, prob = Prob)  # Simulate binary outcome
    ) %>%
  ungroup()
``` 

### Visualizing the data
```
# View first few rows
head(as.data.frame(data), 30) %>% round(2)

# View data frame as aggregated
data %>% 
  group_by(ID) %>%
  summarise(Anxiety = Anxiety[1],
            Participant_Effect = Participant_Effect[1],
            Logit_Prob = Logit_Prob[1],
            Correct_Percent = round(mean(Correct),2)*100) %>%
  round(2) %>% 
  mutate(Correct_Percent = paste0(Correct_Percent,"%")) %>%
  as.data.frame() %>% 
  arrange(Anxiety)
  
```
We can now visualize data from one subject and from all subjects (aggregated) to get a better understanding of what is going on. First let's start by describing our variables:
- `ID`: A unique ID identifier for each subject (n = 20)
- `Trial`: Indicates the order of the trial presented to the subject (total of 30 trials per subject)
- `Anxiety`: A measure of the subject's anxiety level (higher number = more anxiety)
- `Participant_Effect`: Baseline performance for the subject (higher number = participant has higher baseline performance)
- `Logit_Prob`: A logit value that contains linear combination information from both anxiety and subject's baseline performance
- `Prob`: The probability converted from the logit
- `Correct`: A vector of 0's and 1's that indicate if the trial was done correctly or not- the vector corresponds to the probability value.

In the first dataset, we can see all the information that is present for subject ID = 1. We can see there are 30 rows, which represent performance on each individual trial for a cognitive task. The person's anxiety level and their baseline level performance are constant. The logit and the probability are both representing the information but stated in different mathematical terms. The 'Correct' variable is the by product of the 'Prob' value. 

For the second dataset (we won't analyze this, it's just to understand our data better), we can see the anxiety, baseline level performance ('Participant_Effect'), and how each person performed different on the cognitive task (Correct_Percent). We also have the data arranged by 'Anxiety', with the value increasing as we go down each row. Additionally, we can see that when we look at 'Correct_Percent', that there is a trend of the performance somewhat decreasing, which shows that there is likely an effect of anxiety on performance. The reason why there is variability across these scores is due to **subject differences at baseline performance**!

| Single Subject Data | Aggregate Data Across All Subjects |
|---------------------|------------------------------------|
| ![Screenshot 2025-06-20 at 8 29 21 PM](https://github.com/user-attachments/assets/61c86ef1-ab5a-4ef1-8960-c582a186c77c) | ![Screenshot 2025-06-20 at 8 42 13 PM](https://github.com/user-attachments/assets/7a834dfd-53ba-4c07-9b7a-df94dc2a00e6) |

### Running a GLMM
```
# Run the model
glmm <- glmer(Correct ~ Anxiety + (1|ID), family = "binomial", data = data)

# View model output
summary(glmm)
```
The best way to analyze data (aka model the binary outcome) is to use a logistic regression that takes into account the nested structure of the data. The trials themselves are not fully independent, they are nested within subjects- thus our logistic regression will introduce a random effect for subjects. For simplicity sake we can call this model as a generalized linear mixed effects model with a binomial distribution and a logit link function. What this will do is model our outcome **not** as correct or incorrect, but as a **logit**. Therefore our model output will produce estimates that are all logits, which we can then convert into odds ratios or probabilities.

From this output, there are a several things that are of interest to us. We will start from top to bottom. The first thing that should capture our attention are the **Random effects:**. Here we see that the standard deviation of the random effects ID, which is basically how people differ in performance in comparison to each other, is 0.2078. Then we see that we have 600 observations and that these observations are nested within 20 subjects (we have 600 because 20 subjects * 30 trials = 600). From there we can move onto the **Fixed effects:**. Here we can see if a predictor has a significant effect on our outcome. We see that anxiety as a predictor is significant (p < .001) and that for every one point increase in anxiety, the outcome is expected to **drop by 0.0287 log odds**. Thus anxiety significantly leads to poorer performance. The intercept in this model represents the expected performance for someone who is at 0 for anxiety. 

| GLMM Model Output |
|-------------------|
| ![Screenshot 2025-06-20 at 8 50 00 PM](https://github.com/user-attachments/assets/39b626b1-33a0-4deb-943b-ee2f6281be6d) |

### Easier Ways to Interpret Log-Odds
```
# Obtain the odds ratios
exp(fixef(glmm)["Anxiety"]) # Anxiety = 0.9717035
exp(confint(glmm, parm = "Anxiety", method = "Wald")) # With 95% CI

# Prepartion to get performance probability at - 1 SD, mean , + 1 SD of anxiety
mean_anxiety <- mean(data$Anxiety)
sd_anxiety <- sd(data$Anxiety)
anxiety_levels <- c(mean_anxiety - sd_anxiety, mean_anxiety, mean_anxiety + sd_anxiety)

# Calculate the predicted probabilities
predicted_probs <- predict(glmm, newdata = data.frame(Anxiety = anxiety_levels),  type = "response", re.form = NA)
names(predicted_probs) <- c("-1 SD", "Mean", "+1 SD")
predicted_probs

# Make a prediction plot
x_vals <- seq(min(data$Anxiety), max(data$Anxiety), length.out = 100)
predicted_probs <- predict(glmm, newdata = data.frame(Anxiety = x_vals), type = "response", re.form = NA)

# Plot the probability
cbind(x_vals, predicted_probs) %>%
  ggplot(aes(x = x_vals, y = predicted_probs)) +
  geom_point(size = .25) + 
  geom_smooth(se = F, color = "black") + 
  labs(title = "Predicted Probabilities") +
  theme_classic()
```
Interpretation of the log-odds estimate is tricky and awkward- so researchers have figured out transformations that we can do to better explain the relationship between the predictor and the outcome. The ideal approach is to use the **odds ratio** instead. This can be calculated by exponentiating the log-odds with the `exp()` function. We can do this for both the estimate and its confidence interval, which papers like to see reported. By doing this, we get OR = 0.97, 95% CI [0.95, 0.98]. An odds ratio is tell you how the outcome is affected by a 1 unit increase in anxiety. Since the value is less than 1, that means that the outcome is decreasing by an increase in the predictor. To quantify by how much, we can subtract this value from 1 and then multiply by 100. This results in 1 - 0.97 = 0.03 * 100 = 3%. Therefore, we will say that for every one unit increase in anxiety, we expect the odds of performance in the cognitive task to decrease by 3%.

Additionally, we can also calculate from our model what the predicted probabilities of performance would be for someone 1 SD below the mean, someone at the mean, and someone 1 SD above the mean in anxiety. It would be 0.34, 0.26, and 0.19 in that order. 

Lastly, we can also predict what the probability of performance would be for subjects from the full range of values in anxiety and plot them. This is what the plot below is showcasing.

| Predicted Probability of Performance Across Anxiety Levels |
|------------------------------------------------------------|
| ![Screenshot 2025-06-20 at 9 36 09 PM](https://github.com/user-attachments/assets/77a671bd-1b48-45eb-8601-e30187c8ee73) |


