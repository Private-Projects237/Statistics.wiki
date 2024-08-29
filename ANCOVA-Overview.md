# Overview

This page will explain the main concepts of using an ANCOVA. First we will start with an easy example and include graphs to make the ideas behind ANCOVA more grounded. The gist of the ANCOVA is that it's a statistical approach that may control for the effects of a variable that is **not** the main predictor (covariate) on the outcome variable. The best way to think about this is by thinking of variance. When collecting data for an outcome variable, there will be a lot of variance for that variable (you will have scores that deviate from the mean) that can be attributed to many different things. Some of that variance may be explained by your predictor variable and other parts of the variance may be explained by another variable. Thus, a result of using ANCOVA is that there is a reduction to the overall variance of the outcome variable, which then gives you more opportunity to look at the relationship from your predictor of interest and the outcome with more precision.

## Example 1

We will use code in R to create dummy data. This dummy data contains three variables:

- group: factor variable with two levels (A, B)
- prior_knowledge: continuous variable quantifying prior knowledge
- final_exam_score: continuous variable measuring performance on the final exam

```
# Set seed for reproducibility
set.seed(123)

# Number of observations
n <- 50

# Generate group variable (A or B)
group <- rep(c("A", "B"), each = n/2)

# Generate final exam scores (dependent variable)
final_exam_score <- ifelse(group == "A", 
                           rnorm(n/2, mean = 85, sd = 5),
                           rnorm(n/2, mean = 72, sd = 5))
  
# Generate a variable for pior knowledge (covariate)
prior_knowledge <- final_exam_score - 40 + rnorm(n, mean = 40, sd = 7) 

# Combine into a data frame
data <- data.frame(group, prior_knowledge, final_exam_score)
```

This chunk of R code is creating data comprised of 50 observations (n=50; the code was created through ChatGPT then modified). There are two groups (A and B) and the outcome variable (final_exam_score) was created by choosing a random number from a normal distribution with a mean dependent on group type. Thus, this will ensure that there is a group effect on the outcome variable. Lastly, a covariate variable was created by taking the outcome variable and adding values at random from a distribution curve. This creates a variable that is related to the outcome variable but has a little bit of noise put it so they are not the exact same thing.

#### Data visualization

```
# Plotting the the outcome variable based on the main predictor (categorical)
data %>%
  ggplot(aes(x = group, y = final_exam_score)) +
  stat_summary(fun = "mean",
               geom = "bar",
               color = "black",
               fill = "white",
               size = 1,
               width =.5 ) +
  stat_summary(fun.data = mean_cl_normal,
               geom = "errorbar",
               width = .2, size = 1) +
  geom_jitter(width = .1,
              size = 1) +
  labs(title = "Group Differences (unadjusted) of Final Exam Score",
       x = "Group Status",
       y = "Final Exam Score") +
  scale_y_continuous(expand = c(0,0), limits = c(0,100)) +
  theme_classic() 

```
<img width="473" alt="Screenshot 2024-08-29 at 1 01 46 AM" src="https://github.com/user-attachments/assets/880443ed-9e81-4c27-a7bf-1153c1d3dcd3">

**Figure 1**: Notice the group mean differences for the outcome variable. For group A it looks like the mean is around 85 and for group B the mean is lower at around 72. This is no coincidence, the way we structured the code provided these outcomes. The dots on the bar graphs indicate individual scores within each group. Lastly, there are error bars included that tell us where the true population means for this outcome variable are located. 

```
# Plotting the outcome variab;e based on the dependent variable
data %>%
  ggplot(aes(x = prior_knowledge, y = final_exam_score)) +
  geom_point() +
  theme_classic() +
  labs(title = "Prior Knowledge (Covariate) and Final Exam\nScore Scatterplot",
      x = "Prior Knowledge",
      y = "Final Exam Score") +
  geom_smooth(method = "lm",
              se = F,
              color = "black")

```
<img width="473" alt="Screenshot 2024-08-29 at 1 01 52 AM" src="https://github.com/user-attachments/assets/50ea9ade-dd7a-45e4-ab92-00bf7214c3bf">

**Figure 2**: Another important aspect that is not present in **Figure 1** is the relationship between this other variable (covariate) and the outcome. Here we can see by this scatterplot that the variables are covarying, which means that as one variable increases the other tends to do the same- thus there is a relationship here that should be accounted for in any statistical models that we would use.  
