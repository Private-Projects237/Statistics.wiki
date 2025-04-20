# Overview
Here we will be taking a look at the math that underlies a two-way ANOVA. Additionally we will create a function that will be able to spit out step by step the calculation for each part. 

## Underlying Math Behind a Two-Way ANOVA
We are essentially taking the variance of the outcome and then identifying what proportion of the outcome is explained by the factors in the model vs what is not. To do this we need to calculate **five** types of sums of squares:
1. Total Sums of Squares
2. Sums of Squares for FactorA
3. Sums of Squares for FactorB
4. Sums of Squares for FactorA x FactorB
5. Residual (Error) Sums of Squares

Then we will need to calculate **four** types of degrees of freedom:
1. Degrees of Freedom for FactorA
2. Degrees of Freedom for FactorB
3. Degrees of Freedom for the A x B Interaction
4. Degrees of Freedom for the Residuals

Then we will use the Sum of Squares and Degrees of Freedom to Calculate Mean Squares
1. Mean Squares for FactorA
2. Mean Squares for FactorB
3. Mean Squares for the A x B Interaction
4. Mean Squares for the Residuals

Lastly we will use the Mean Squares to calculate the F statistic
1. F for FactorA
2. F for FactorB
3. F for the A x B Interaction


### Custom Function
The function below is pretty big but we will be breaking down its components to explain exactly how it is calculating each component needed for the ANOVA results. We can essentially calculate everything except the p-values. 

```
Comprehensive_two_way_ANOVA <- function(Outcome,FactorA, FactorB){
  
  # Generate a dataset
  dat <- data.frame(Outcome, FactorA, FactorB)
  
  # Calculate all the means needed for the ANOVA
  grand_mean = mean(Outcome)
  FactorA_means <- aggregate(Outcome~FactorA, dat, mean)
  FactorB_means <- aggregate(Outcome~FactorB, dat, mean)
  cell_means <- aggregate(Outcome~FactorA + FactorB, dat, mean)
  
  # Combine the calculated means into one dataset plus sample size
  df <- cell_means %>%
    rename(cell_means = Outcome) %>%
    mutate(grand_mean = grand_mean) %>%
    left_join(FactorA_means %>% rename(FactorA_mean = Outcome), by = "FactorA") %>%
    left_join(FactorB_means %>% rename(FactorB_mean = Outcome), by = "FactorB") %>%
    left_join(
      dat %>%
        group_by(FactorA, FactorB) %>%
        summarise(n = n(), .groups = "drop"),
      by = c("FactorA", "FactorB")
    )
  
  # Calculate the sums of squares
  SS_total <- sum((Outcome - grand_mean)^2)
  SS_factorA <- sum(table(FactorA) * (FactorA_means$Outcome - grand_mean)^2) 
  SS_factorB <- sum(table(FactorB) * (FactorB_means$Outcome - grand_mean)^2) 
  SS_interaction <- sum(df$n * (df$cell_means - df$FactorA_mean - df$FactorB_mean + df$grand_mean)^2)
  SS_residual <- sum(SS_total - SS_factorA - SS_factorB  - SS_interaction)
  
  # degrees of freedom
  df_FactorA <- nrow(FactorA_means) -1
  df_FactorB <- nrow(FactorB_means) -1
  df_interaction <- nrow(FactorA_means) * nrow(FactorB_means)
  df_residual <- nrow(dat) - (df_FactorA + df_FactorB + df_interaction + 1)
  
  # Calculate Mean Squares
  MS_FactorA<- SS_factorA / df_FactorA
  MS_FactorB <- SS_factorA / df_FactorB
  MS_interaction <- SS_interaction / df_interaction
  MS_residual <- SS_residual / df_residual
  
  # Calculate F statistics
  F_FactorA <- MS_FactorA / MS_residual
  F_FactorB <- MS_FactorB / MS_residual
  F_iteraction <- MS_interaction / MS_residual
  
  # Create an ANOVA table
  df2 <- data.frame(Source = c("FactorA", "FactorB","A x B Interaction", "Residuals", "Total"),
                    SS = c(round(SS_factorA,3),
                           round(SS_factorB,3),
                           round(SS_interaction,3),
                           round(SS_interaction,3),
                           round(SS_total,3)),
                    Df = c(df_FactorA, df_FactorB, df_interaction, df_residual, NA),
                    MS = c(MS_FactorA, MS_FactorB, MS_interaction, MS_residual, NA),
                    F_stat = c(F_FactorA, F_FactorB, F_iteraction, NA, NA))
  
  # Return list
  return_list <- list(
    All_means = df,
    Anova_Table = df2
    )
  
  return(return_list)
}
```

## Practice 1 (two-way ANOVA)
### Generating data
```
# Set seed
set.seed(123)

# Factors
group <- factor(rep(c("G1", "G2", "G3"), each = 20))  # 3 levels of Factor A
sex <- factor(rep(rep(c("M", "F"), each = 10), times = 3))  # 2 levels of Factor B

# True means
group_effects <- c(G1 = 50, G2 = 55, G3 = 60)
sex_effects <- c(M = 0, F = 3)  # Females score 3 higher
interaction_effects <- matrix(c(0, 0, 0,   # G1:M, G2:M, G3:M
                                0, 2, -2),  # G1:F, G2:F, G3:F
                              nrow = 3, byrow = FALSE)  # group × sex

# Generate outcome
outcome <- numeric(length(group))
for (i in 1:length(group)) {
  g <- group[i]
  s <- sex[i]
  outcome[i] <- group_effects[g] + sex_effects[s] +
    interaction_effects[which(levels(group)==g), which(levels(sex)==s)] +
    rnorm(1, 0, 5)  # Add noise
}

# Data frame
dat <- data.frame(outcome, group, sex)
head(dat)
```
### Running the `Comprehensive_two_way_ANOVA()` function
```

```
| `Comprehensive_two_way_ANOVA()` Output |
|----------------------------------------|
| <img width="483" alt="Screenshot 2025-04-20 at 1 46 00 AM" src="https://github.com/user-attachments/assets/476643b0-18e7-4aeb-bea6-19fe51f942cf" /> |
- The main advantage of the custom function is that it shows you the descriptive statistics needed to produce the ANOVA output. It first start by returning a table of means. 
