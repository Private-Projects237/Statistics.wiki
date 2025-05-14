# Overview
This wikipage will serve as an introduction to **measurement invariance (MI)**, which is a concept widely seen in categorical CFA papers. Essentially, MI is a way to investigate if the scale/s of an assessment work in the same way across groups, time points, or contexts. For example, MI can confirm whether the scales of an assessment are capturing the same information between boys and girls or can indicate if there are differences. This information is very useful, especially in terms of understanding how items or scales in general capture information across groups. 

## Step 1: Generating some dummy data
```
# Load required packages
library(lavaan)  # For CFA and MI testing
library(MASS)    # For multivariate normal data generation
set.seed(123)    # For reproducibility

# Function to generate categorical data for a single-factor model
generate_categorical_data <- function(n, loadings, thresholds, factor_mean = 0, factor_var = 1) {
  # n: sample size
  # loadings: vector of factor loadings (length = number of items)
  # thresholds: list of thresholds for each item (2 thresholds for 3 categories)
  n_items <- length(loadings)
  # Generate latent factor scores
  eta <- rnorm(n, mean = factor_mean, sd = sqrt(factor_var))
  # Generate continuous item scores
  item_scores <- matrix(NA, n, n_items)
  for (i in 1:n_items) {
    item_scores[,i] <- loadings[i] * eta + rnorm(n, 0, sqrt(1 - loadings[i]^2))
  }
  
  # Convert to categorical (3 levels: 0, 1, 2)
  cat_data <- matrix(NA, n, n_items)
  for (i in 1:n_items) {
    cat_data[,i] <- cut(item_scores[,i], 
                        breaks = c(-Inf, thresholds[[i]][1], thresholds[[i]][2], Inf), 
                        labels = c(0, 1, 2), 
                        include.lowest = TRUE, 
                        right = FALSE)
    cat_data[,i] <- as.numeric(as.character(cat_data[,i]))
  }
  colnames(cat_data) <- paste0("item", 1:n_items)
  return(data.frame(cat_data))
}

# Parameters for data generation
n_per_group <- 500  # Sample size per group
items <- 5          # Number of items

# --- Non-Invariant Data ---
# Group 1 (e.g., boys): Standard loadings and thresholds
loadings_g1 <- c(0.7, 0.7, 0.7, 0.7, 0.7)
thresholds_g1 <- list(c(-1, 1), c(-1, 1), c(-1, 1), c(-1, 1), c(-1, 1))  # Same thresholds for simplicity
data_g1_noninv <- generate_categorical_data(n_per_group, loadings_g1, thresholds_g1)

# Group 2 (e.g., girls): Different loadings and thresholds (violates MI)
loadings_g2 <- c(0.9, 0.9, 0.5, 0.5, 0.5)  # Different loadings
thresholds_g2 <- list(c(-0.5, 1.5), c(-0.5, 1.5), c(-1.5, 0.5), c(-1.5, 0.5), c(-1.5, 0.5))  # Different thresholds
data_g2_noninv <- generate_categorical_data(n_per_group, loadings_g2, thresholds_g2)

# Combine data with group indicator
data_noninv <- rbind(data_g1_noninv, data_g2_noninv)
data_noninv$group <- rep(c("boys", "girls"), each = n_per_group)

# --- Invariant Data ---
# Both groups have identical loadings and thresholds
data_g1_inv <- generate_categorical_data(n_per_group, loadings_g1, thresholds_g1)
data_g2_inv <- generate_categorical_data(n_per_group, loadings_g1, thresholds_g1)  # Same parameters
data_inv <- rbind(data_g1_inv, data_g2_inv)
data_inv$group <- rep(c("boys", "girls"), each = n_per_group)
```
The code above is creating two datasets that contain items that load onto one scale through the custom made `generate_categorical_data()` function. This function takes the desired sample size ('n'), the standardized factor loadings for each of the items that make up the unidimensional scale ('loadings'), and the thresholds that represent the theta value for when there is a 50% of getting a response or its next ordinal response ('thresholds'). Since we to simulate items that have three types of responses, we will need to set two thresholds for each item, and we can do that by using lists.

We are using this function four times, to create data for both boys and girls, where in one case the data between boys and girls use different values for the factor loadings and thresholds, and in the second case these inputs are the same. Thus, this will simulate datasets that will produce **invariant** and **non-invariant** results when comparing categorical CFA outputs between boys and girls.

```
data_noninv %>%
  pivot_longer(
    cols      = item1:item5,
    names_to  = "item",
    values_to = "response"
  ) %>%
  count(item, group, response) %>%     
  arrange(item, group, response) %>%
  group_by(item, group) %>%               
  mutate(
    prop = round(n / sum(n),2)                      
  ) %>%
  ungroup() %>%
  pivot_wider(names_from = item, values_from = c(n,prop)) %>%
  data.frame()


data_inv %>%
  pivot_longer(
    cols      = item1:item5,
    names_to  = "item",
    values_to = "response"
  ) %>%
  count(item, group, response) %>%     
  arrange(item, group, response) %>%
  group_by(item, group) %>%               
  mutate(
    prop = round(n / sum(n),2)                      
  ) %>%
  ungroup() %>%
  pivot_wider(names_from = item, values_from = c(n,prop)) %>%
  data.frame()
``` 

| Invariate Dataset |
|-------------------|
|  <img width="819" alt="Screenshot 2025-05-14 at 2 15 18 PM" src="https://github.com/user-attachments/assets/cdf49004-11f6-42be-a7da-8d5a76381856" /> |



| Non- Invariate Dataset |
|------------------------|
| <img width="819" alt="Screenshot 2025-05-14 at 2 15 36 PM" src="https://github.com/user-attachments/assets/ec236967-d69c-45e4-8d78-aee43ff3a334" /> |
