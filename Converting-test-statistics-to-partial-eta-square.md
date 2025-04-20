# Overview
This wiki page will serve as a reference to transform test statistics into partial eta square.

### What is partial-eta squared?
This is an effect size that measures how much of the variance is explained by a main effect or interaction after controlling for the effects of the other predictors in the model. This is the preferred approach to report effect sizes, unlike eta-square. 
```math

\eta_p^2 = \frac{SS_{effect}}{SS_{effect} + SS_{error}}

```
### How would you calculate partial eta-squared in R?
You can do it by hand by using the formula from above. When you run an ANOVA model, use the `summary()` function to produce the sum of squares, degrees of freedom, the mean square values, the F statistic and the corresponding p-value of the main/interaction effects. Use that information to calculate eta-squared. If you are scared of making a mistake you could use the `eta_square()` function on the model from the 'effectsize' package. 

### How to calculate partial eta square from the F-statistic and degrees of freedom?
In many cases you will not have the information from the sum of squares to calculate partial eta square in the traditional way. Luckily, you can calculate this from the F-statistic and degrees of freedom of the corresponding effect. This is what the equation looks like. 
```math
\eta_p^2 = \frac{F \times df_{effect}}{F \times df_{effect} + df_{error}}
```

### Calculate Partial Eta-Squared from F-statistic and Degrees of Freedom Custom Function
- Use this for calculating partial eta-squared from tests statistics reported in papers. This should help with reporting effect sizes when writing a manuscript or doing a meta.
```
# Create a custom function
Partial_eta_s_from_f_and_df <- function(f_stat, df_effect, df_error){
  (f_stat * df_effect)/(f_stat * df_effect + df_error)
}
```


## Example 1 in R

### Generate the data and run a one-way ANOVA

```
# Set seed
set.seed(123)

# Create a factor with 3 groups
group <- factor(rep(c("A", "B", "C"), each = 30))

# Generate data with different means
value <- c(
  rnorm(30, mean = 50, sd = 10),
  rnorm(30, mean = 55, sd = 10),
  rnorm(30, mean = 60, sd = 10)
)

# Combine into a data frame
data <- data.frame(group, value)

# get to know our data
summary(data)

# run the model
anova_model <- aov(value ~ group, data = data)
(anova_table <- summary(anova_model)[[1]])
```

### Calculate partial eta-square by hand
```
# Calculate partial eta-square 
SS_effect <- anova_table["group","Sum Sq"]
SS_error <- anova_table["Residuals","Sum Sq"]
(partial_eta_sq <- SS_effect / (SS_effect + SS_error))
```
### Calculate partial eta-square using a built in function
```
# Confirm eta-square was calculate correctly
library(effectsize)
eta_squared(anova_model)
```
### Calculate partial eta-square from the F statistic and degrees of freedom
```
# Calculate partial eta-square (from F statistic)
f_stat <- anova_table["group","F value"]
df_effect <- anova_table["group","Df"]
df_error <- anova_table["Residuals","Df"]
(partial_eta_sq_f <- (f_stat * df_effect)/(f_stat * df_effect + df_error))
```

### Compare the eta square from the different approaches

| R Code Output for Partial Eta-Squared Calculations |
|----------------------------------------------------|
| ![Screenshot 2025-04-19 at 9 11 18 PM](https://github.com/user-attachments/assets/1674f34e-a03a-42f2-92bd-4edd17fd5d16) |


