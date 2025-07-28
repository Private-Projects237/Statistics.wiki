# Overview
The goal of this wiki is generate several datasets and test to see whether modeling predictors as quadratic can improve model fit. We will not spend much time emphasizing on creating the dataset but more on interpreting the plots and how that relates to the model that will best explain the outcome. Additionally, nested data was prioritized since using the `anova()` function for model comparison can directly present the number of parameters that had to be estimated by using quadratic modeling. 


# Part 1: Income Dataset
The following datasets were generated with the help of Grok. They are showcasing the relationship between age and income by years of experience (1-5) and sex (m, f). Three datasets were generated, one where the relationship between age and income is linear for both sexes, another where this relationship is quadratic, and one where this relationship is quadratic but only for one sex.

**Generating the datasets**
```
set.seed(123)
n_people <- 100
obs_per_person <- 5
total_obs <- n_people * obs_per_person
library(ggplot2)

# Dataset 1: Linear relationship for both males and females
dummy_data_linear <- data.frame(
  person_id = factor(rep(1:n_people, each = obs_per_person)),
  age = rep(runif(n_people, 20, 60), each = obs_per_person),  # Base age per person
  experience = rep(1:obs_per_person, times = n_people),       # 1-5 years of experience
  gender = factor(rep(sample(c(0, 1), n_people, replace = TRUE), each = obs_per_person), 
                  labels = c("Male", "Female"))
) %>%
  mutate(
    age_centered = age - mean(age),  # Center age around its mean
    # Income model: Linear effect for both genders, no quadratic terms
    income = 30000 +  # Base income
      500 * age_centered +  # Linear age effect (both genders)
      2000 * experience +  # Linear effect of experience (2000/year)
      5000 * (gender == "Female") +  # Females have higher base income
      rnorm(n_people, sd = 5000)[person_id] +  # Random intercept per person
      rnorm(total_obs, sd = 2000)  # Residual error
  )

# Dataset 2: Quadratic relationship for both males and females
dummy_data_quadratic <- data.frame(
  person_id = factor(rep(1:n_people, each = obs_per_person)),
  age = rep(runif(n_people, 20, 60), each = obs_per_person),  # Base age per person
  experience = rep(1:obs_per_person, times = n_people),       # 1-5 years of experience
  gender = factor(rep(sample(c(0, 1), n_people, replace = TRUE), each = obs_per_person), 
                  labels = c("Male", "Female"))
) %>%
  mutate(
    age_centered = age - mean(age),  # Center age around its mean
    # Income model: Quadratic effect for both genders
    income = 30000 +  # Base income
      500 * age_centered +  # Linear age effect (both genders)
      (-40 * age_centered^2) +  # Quadratic effect for both genders
      2000 * experience +  # Linear effect of experience (2000/year)
      5000 * (gender == "Female") +  # Females have higher base income
      rnorm(n_people, sd = 5000)[person_id] +  # Random intercept per person
      rnorm(total_obs, sd = 2000)  # Residual error
  )


# Generate the third and final dataset
dummy_data_mixed <- data.frame(
  person_id = factor(rep(1:n_people, each = obs_per_person)),
  age = rep(runif(n_people, 20, 60), each = obs_per_person),  # Base age per person
  experience = rep(1:obs_per_person, times = n_people),       # 1-5 years of experience
  gender = factor(rep(sample(c(0, 1), n_people, replace = TRUE), each = obs_per_person), 
                  labels = c("Male", "Female"))
) %>%
  mutate(
    age_centered = age - mean(age),  # Center age around its mean
    # Income model:
    # - Quadratic effect for males: strong linear and quadratic terms
    # - For females: minimal/no quadratic effect, similar linear effect
    # - Experience: linear increase in income, same for both genders
    income = 30000 +  # Base income
      500 * age_centered +  # Linear age effect (both genders)
      (-40 * age_centered^2) * (gender == "Male") +  # Strong quadratic for males
      (0 * age_centered^2) * (gender == "Female") +  # No quadratic for females
      2000 * experience +  # Linear effect of experience (2000/year)
      5000 * (gender == "Female") +  # Females have higher base income
      rnorm(n_people, sd = 5000)[person_id] +  # Random intercept per person
      rnorm(total_obs, sd = 2000)  # Residual error
  )
```
**Visualizing the datasets**

```
# Visualize Dataset 1 (Linear for both)
ggplot(dummy_data_linear, aes(x = age_centered, y = income, color = gender)) +
  geom_point(alpha = 0.5) +
  geom_smooth(se = FALSE) +
  facet_wrap(~ experience) +
  theme_minimal() +
  labs(title = "Linear Model: Income vs. Centered Age\nby Gender and Experience",
       x = "Centered Age", y = "Income")

# Visualize Dataset 2 (Quadratic for both)
ggplot(dummy_data_quadratic, aes(x = age_centered, y = income, color = gender)) +
  geom_point(alpha = 0.5) +
  geom_smooth( se = FALSE) +
  facet_wrap(~experience) +
  theme_minimal() +
  labs(title = "Quadratic Model: Income vs. Centered Age\nby Gender and Experience",
       x = "Centered Age", y = "Income")

# Visualize Dataset 3 (Quadratic for one and Linear for the other)
ggplot(dummy_data_mixed, aes(x = age_centered, y = income, color = gender)) +
  geom_point(alpha = 0.5) +
  geom_smooth( se = FALSE) +
  facet_wrap(~experience) +
  theme_minimal() +
  labs(title = "Quadratic and Linear Model: Income vs. Centered Age\nby Gender and Experience",
       x = "Centered Age", y = "Income")
```

| Linear Data | Quadratic data | Mixed data |
|-------------|----------------|------------|
| <img width="539" height="420" alt="Screenshot 2025-07-27 at 7 25 15 PM" src="https://github.com/user-attachments/assets/0d235e56-dcac-4c1b-8643-8a7e62c5d381" /> | <img width="539" height="420" alt="Screenshot 2025-07-27 at 7 25 25 PM" src="https://github.com/user-attachments/assets/47e60d6b-2f07-4765-8f86-999dcbe002d8" /> | <img width="539" height="420" alt="Screenshot 2025-07-27 at 7 25 36 PM" src="https://github.com/user-attachments/assets/fa09454e-79f2-4077-b3c6-377dc2aabb4c" /> |




