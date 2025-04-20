# Overview

```
Comprehensive_one_way_ANOVA <- function(Outcome, FactorA){
  
  # Generate a dataset
  dat <- data.frame(Outcome, FactorA)
  
  # Calculate all the means needed for the ANOVA
  grand_mean = mean(Outcome)
  FactorA_means <- aggregate(Outcome~FactorA, dat, mean)
  
  # Calculate the sums of squares
  SS_total <- sum((Outcome - grand_mean)^2)
  
  # Calculate SS of squares individaually
  df <- dat %>%
    group_by(FactorA) %>%
    reframe(n = length(FactorA),
            FactorA_mean = mean(Outcome), 
            grand_mean) %>%
    unique() %>%
    mutate(
      mean_diff = FactorA_mean - grand_mean,
      mean_diff_sq = mean_diff^2,
      mean_diff_sq_x_n = mean_diff_sq * n,
      FactorA_SS = sum(mean_diff_sq_x_n)
    )
  
  # Calculate residual sum of squares
  SS_residual = SS_total - df$FactorA_SS[1]
  
  # degrees of freedom
  df_FactorA <- nrow(FactorA_means) -1
  df_within <- nrow(dat) - length(levels(dat$FactorA))
  df_total <- length(Outcome) - 1
  
  # Create a dataframe to show how degrees of freedom are calculated
  df2 <- data.frame(
    Source = c("FactorA", "Residual", "Total"),
    Equation = c("a-1","n-a","n-1"),
    df = c(df_FactorA, df_within, df_total)
  )
  
  # Calculate Mean Squares
  MS_FactorA <- df$FactorA_SS[1] / df_FactorA
  MS_residual <- SS_residual / df_within
  
  # Calculate F statistics
  F_FactorA <- MS_FactorA / MS_residual
  
  # Create an ANOVA table
  df3 <- data.frame(Source = c("FactorA", "Residuals", "Total"),
                    Df = c(df_FactorA, df_within, df_total),
                    SS = c(round(df$FactorA_SS[1],3),
                           round(SS_residual[1],3),
                           round(SS_total[1],3)),
                    MS = c(MS_FactorA, MS_residual, NA),
                    F_stat = c(F_FactorA, NA, NA))
  
  # Return list
  return_list <- list(
    All_means = df,
    Degrees_of_Freedom = data.frame(df2),
    Anova_Table = data.frame(df3)
  )
  
  return(return_list)
}

```