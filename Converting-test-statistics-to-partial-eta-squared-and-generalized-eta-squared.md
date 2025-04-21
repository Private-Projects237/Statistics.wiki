# Overview
From the previous wiki pages we have discussed more or less how to obtain partial eta-squared from ANOVAS that use between-subject designs, aka there is no repeated measures. There are a couple of problems that need to be addressed from this. For starters, partial eta-squared has a couple of problems that may not make it the best effect size to report. For starters, partial eta-squared does not do a good job at capturing the proper effect size of within subject factors. This is because it is calculated by only using the error associated with the error from the within-subject part of the variance, thus inflating its value. Additionally, partial eta-squared is known for being difficult to generalize to other studies because it is dependent on the model that was used. This means that partial eta-squared compared across studies that investigated the same effect, could have different effect sizes because the models vary by the number of covariates used and stuff like that. An alternative approach is to calculate generalized eta-squared. This approach, while not popular and probably not as well known as eta-squared, could get around these issues. Thus, the goal of this wiki page is to calculate both from mixed ANOVAS and to calculate them from test-statistics and degrees of freedom.

### Calculating from Sum of Squares
**Partial Eta-Squared**
```math
\eta_p^2 = \frac{SS_{effect}}{SS_{effect} + SS_{error}}
```
**Generalized Eta-Squared**
```math
\eta_g^2 = \frac{SS_{effect}}{SS_{total}}
```
```math
SS_{total} = SS_{Group} + SS_{Time} + SS_{Group:Time} + SS_{error}
```

### Calculating from Test Statistics
**Partial Eta-Squared**
```math
\eta_p^{2} = \frac{F \times df_{effect}}{F \times df_{effect} + df_{effect}}
```
**Generalized Eta-Squared**
```math
\eta_g^2 = \frac{SS_{effect}}{SS_{total}}
```
```math
SS_{effect} = F \times df_{effect} \times MS_{error}
```
```math
SS_{error} = MS_{error} \times df_{error}
```
Set $`MS_{error} = 1`$ for relative SS, then normalize

## Part 1: Generating Data with One Between-Subject Factor and One Within-Subject Factor
```
# Set seed
set.seed(123)

# Parameters
n_per_group <- 30
n_timepoints <- 2
groups <- c("Control", "Treatment")
times <- c("Pre", "Post")

# Create subject IDs
subject_id <- 1:(n_per_group * length(groups))
Group <- rep(groups, each = n_per_group)

# Simulate repeated measures for each subject
dat <- data.frame(
  Subject = rep(subject_id, each = n_timepoints),
  Group = rep(Group, each = n_timepoints),
  Time = rep(times, times = length(subject_id))
)

# Simulate scores
dat <- dat %>%
  mutate(
    Score = case_when(
      Group == "Control"   & Time == "Pre"  ~ rnorm(n(), mean = 45, sd = 8),
      Group == "Control"   & Time == "Post" ~ rnorm(n(), mean = 57, sd = 8),
      Group == "Treatment" & Time == "Pre"  ~ rnorm(n(), mean = 52, sd = 8),
      Group == "Treatment" & Time == "Post" ~ rnorm(n(), mean = 63, sd = 8)
    )
  )
```

## Part 2: Visualize the data
```
# Visualize the data
dat %>%
  mutate(Time = factor(Time, levels = c("Pre","Post"))) %>%
  ggplot(aes(x = Time, y = Score, fill = Group, shape = Group)) +
  geom_jitter(position = position_jitterdodge(jitter.width = 0.1, dodge.width = 0.8), size = 0.4) +
  stat_summary(fun = "mean", geom = "point", size = 5, position = position_dodge(width = 0.8)) +
  stat_summary(fun.data = "mean_cl_boot", geom = "errorbar", width = 0.2, position = position_dodge(width = 0.8)) +
  facet_grid(~Group) +
  theme_classic()
```
| Mixed-ANOVA Graph |
|-------------------|
| <img width="650" alt="Screenshot 2025-04-20 at 8 08 56 PM" src="https://github.com/user-attachments/assets/5fd2fd6f-f034-49be-9036-2e2dabe83173" /> |

## Part 3: Running an ANOVA
```
# Convert variables to factors
dat$Group <- factor(dat$Group)
dat$Time <- factor(dat$Time)

# Run mixed ANOVA
anova_result <- aov(Score ~ Group * Time + Error(Subject/Time), data = dat)
summary(anova_result)
```
| ANOVA Summary Output |
|----------------------|
| <img width="480" alt="Screenshot 2025-04-20 at 8 09 47 PM" src="https://github.com/user-attachments/assets/88b18bc0-01e9-4e6b-bf00-3def34025a8b" /> |

From this output, it seems the one that meaningful is the bottom part which is the `Error: Within` section. Here we see our main effects and interactions, their degrees of freedom and SS, and their F value and associate p-values. This is what we would report for the omnibus test.

We can see from our results that Time is significant and that Group and Group x Time are not. This indicates that the marginal means of Time are significantly different from each other (Pre vs Post). 

## Part 4: Calculating Effect Sizes from Sum of Squares
```
# Obtain their effect size
library(effectsize)
eta_squared(anova_result, partial = TRUE)
eta_squared(anova_result, generalized = TRUE)
```
| `eta_squared()` Output | 
|------------------------|
| <img width="509" alt="Screenshot 2025-04-20 at 8 58 22 PM" src="https://github.com/user-attachments/assets/4ec5eb9f-83d5-4b4b-bfdc-7d6e9895a732" /> |

**Ignore the warning**: They apply directly to the non within portion of the variance, which we do not care for. What we are truly interested in are the effect sizes of the 'Within' rows. We see that the function `eta_squared()` easily calculates partial eta-squared and generalized eta-squared. We also see that for this example, they are identical, and that is okay. We can showcase this by calculating the eta's ourselves. 

From the ANOVA summary table we know:
- $`SS_{Group}`$ = 238.2
- $`SS_{Time}`$ = 715
- $`SS_{Group:Time}`$ = 23 
- $`SS_{error}`$ = 7186
- $`SS_{Total}`$ = 7186 + 23 + 715 + 238.2 = 8162.2

Therefore to calculate **partial eta-squared** we can:
- $`\eta_{p_{Group}}^2 = \frac{238.2}{238.2 + 7186} = 0.032`$
- $`\eta_{p_{Time}}^2 = \frac{714.8}{714.8 + 7186} = 0.090`$
- $`\eta_{p_{Group:Time}}^2 = \frac{23.1}{23.1 + 7186} = 0.003`$

To calculate **generalized eta-squared** (or adjusted for Within-Subjects)
- $`\eta_{g_{Group}}^2 = \frac{238.2}{8162.2} = 0.029`$
- $`\eta_{g_{Time}}^2 = \frac{714.8}{8162.2} = 0.090`$
- $`\eta_{g_{Group:Time}}^2 = \frac{23.1}{8162.2} = 0.003`$

## Part 5: Calculating Effect Sizes from Test-Statistics
In many cases, we will not have the Sums of Squares to calculate these effect sizes as intended. However, we can still calculate them using test-statistics, which we will now demonstrate.

From the ANOVA summary table we know:
- $`F_{Group}`$ = 3.779
- $`F_{Time}`$ = 11.340
- $`F_{Group:Time}`$ = 0.366
- $`df_{Group}`$ = 1
- $`df_{Time}`$ = 1
- $`df_{Group:Time}`$ = 1
- $`df_{Error}`$ = 114

Therefore to calculate **partial eta-squared** we can:
- $`\eta_{p_{Group}}^2 = \frac{3.779 \times 1}{3.779 \times 1 + 114} = 0.032`$
- $`\eta_{p_{Time}}^2 = \frac{11.340 \times 1}{11.340 \times 1 + 114} = 0.090`$
- $`\eta_{p_{Group:Time}}^2 = \frac{0.366 \times 1}{0.366 \times 1 + 114} = 0.003`$

And to calculate **generalized eta-squared** we need to reconstruct the Sums of Squares, essentially solving for them. For this to work, we need to assume $`MS_{Error} = 1`$
- $`SS_{Group} = F \times df_{Group} \times MS_{Error} = 3.779 * 1 * 1 = 3.779`$
- $`SS_{Time} = F \times df_{Time} \times MS_{Error} = 11.348 * 1 * 1 = 11.348`$
- $`SS_{Group:Time} = F \times df_{Group:Time} \times MS_{Error} = 0.366 * 1 * 1 = 0.366`$
- $`SS_{Error} = MS_{Error} \times df_{error} = 1 * 114 = 114`$
- $`SS_{Total} =  SS_{Group} + SS_{Time} + SS_{Group:Time} + SS_{error} = 3.779 + 11.348 + 0.366 + 114 = 129.485`$
- $`SS_{Total,Within} = SS_{Time} + SS_{Group:Time} + SS_{error} = 11.348 + 0.366 + 114 = 125.706`$

With the fully reconstructed sum of squares, we can now calculate the generalized eta-squared
- $`\eta_{g_{Group}}^2 = \frac{3.779}{129.485} = 0.029`$
- $`\eta_{g_{Time}}^2 = \frac{11.340}{125.706} = 0.090`$
- $`\eta_{g_{Group:Time}}^2 = \frac{125.706}{125.706} = 0.003`$


## Part 6: Calculating Effect Sizes from Test-Statistics Using Custom Code
```
# Create a custom function
Partial_eta_s_from_f_and_df <- function(f_stat, df_effect, df_error){
  (f_stat * df_effect)/(f_stat * df_effect + df_error)
}
```
```
# Create a template for the Anova_Table
Anova_Table <- data.frame(
  Source = c("Group", "Time", "Group:Time", "Error"),
  Type = c("Between", "Within", "Within", "Error"),
  F_stat = c(3.779, 11.348, 0.366, NA),
  df = c(1, 1, 1, 114)
)

# For this function to work you must have the full summary of the ANOVA
Generalized_eta_s_from_f_and_df <- function(Anova_Table){
  # Create a dataframe that follows the following template:
  #Anova_Table <- data.frame(
    #Source = c("Group", "Time", "Group:Time", "Error"),
    #Type = c("Between", "Within", "Within", "Error"),
    #F_stat = c(3.779, 11.348, 0.366, NA),
    #df = c(1, 1, 1, 114)
  #)
  # It is important that you correctly differentiate between "Between" and "Within" factors
  # You must include every predictor in the model for this to work
  
  # Create a value for MS_error
  MS_error = 1
  
  # Calculate the Between, Within, and Error SS
  Anova_Table <- Anova_Table %>%
    mutate(SS = ifelse(Type != "Error", F_stat * df,
                       MS_error * df))
  
  # Obtain the sum of the Between
  Between_sums <- sum(Anova_Table[Anova_Table$Type == "Between", "SS"])
  
  # Calculate Total SS
  Anova_Table <- Anova_Table %>%
    mutate(TSS = ifelse(Type == "Between", sum(SS),
                        sum(SS) - Between_sums))
  
  # Calculate the generalized eta-squared
  Anova_Table <- Anova_Table %>%
    mutate(g_eta_2 = SS/TSS)
  
  # Return the table
  return(Anova_Table)
  
}
```

The partial eta-squared it much an easier function to use. You just need the F-statistic, its corresponding degree of freedom and the degree of freedom from the errors, both of which are easily reported in a manuscript.
```
Partial_eta_s_from_f_and_df(3.779, 1, 114)
Partial_eta_s_from_f_and_df(11.340, 1, 114)
Partial_eta_s_from_f_and_df(0.366, 1, 114)
```
| Output from  `Partial_eta_s_from_f_and_df()`|
|---------------------------------------------|
| <img width="394" alt="Screenshot 2025-04-20 at 9 54 55 PM" src="https://github.com/user-attachments/assets/d398ac4e-2880-478e-8789-5e8fd7af1763" /> |

To calculate the generalized eta-squared, it will require a bit more work because the output of every predictor in the model must be present for it to work.
| Output from  `Generalized_eta_s_from_f_and_df()`|
|---------------------------------------------|
| <img width="441" alt="Screenshot 2025-04-20 at 9 58 37 PM" src="https://github.com/user-attachments/assets/b8e8e50e-15e2-49a2-99bf-c34079982d52" /> |



