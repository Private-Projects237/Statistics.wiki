Here we will be discussing two parameter IRT models (2PL) by going through some examples in R. We will be creating two datasets, one with items whose performance was chosen at random (binary: 0's and 1's) and another that has more of a consistent pattern with these items (also binary: 0's and 1's).


## Part 1: Creating the datasets

Copy this chunk to generate random data
```
# Dataset 1
# Set seed for reproducibility
set.seed(123)

# Number of subjects and items
n_subjects <- 150
n_items <- 25

# Create a matrix of random binary responses (0s and 1s)
response_data1 <- matrix(rbinom(n_subjects * n_items, 1, 0.5), 
                        nrow = n_subjects, ncol = n_items)

# Create ID column
ids <- 1:n_subjects
ds1 <- rep(c('dataset1'), length(ids))

# Combine IDs with response data into a data frame
dummy_data1 <- data.frame(ID = ids, data=ds1, response_data1)

# Name the item columns for clarity
colnames(dummy_data1) <- c("ID", "data",paste0("Item", 1:n_items))
```

Copy this data to get less randomized data
```
# Dataset 2
# Step 1: Simulate subject abilities (theta) from N(0, 1)
theta <- rnorm(n_subjects, mean = 0, sd = 1)

# Step 2: Define item parameters
# Difficulties (b) ranging from -2 to +2, evenly spaced
b <- seq(-2, 2, length.out = n_items)
# Discrimination (a) ranging from 0.5 to 2.0, slightly varied
a <- runif(n_items, min = 0.5, max = 2.0)

# Step 3: Generate response probabilities using 2PL formula
probs <- matrix(NA, nrow = n_subjects, ncol = n_items)
for (i in 1:n_subjects) {
  for (j in 1:n_items) {
    probs[i, j] <- 1 / (1 + exp(-a[j] * (theta[i] - b[j])))
  }
}

# Step 4: Simulate binary responses (0s and 1s) based on probabilities
response_data2 <- matrix(rbinom(n_subjects * n_items, 1, probs), 
                        nrow = n_subjects, ncol = n_items)

# Step 5: Create data frame with IDs
ids <- 1:n_subjects
ds2 <- rep(c('dataset2'), length(ids))
dummy_data2 <- data.frame(ID = ids, data = ds2, response_data2)
colnames(dummy_data2) <- c("ID", "data", paste0("Item", 1:n_items))
```

## Part 2: Visualizing the data

We can merge these datasets together (`rbind()`) and then calculate the proportion of correct responses by item and dataset. We can then plot the responses to get a sense of how randomly created data looks like vs data that was meant to be more meaningful

```
item_order <- paste0("Item",25:1)

rbind(dummy_data1, dummy_data2) %>%
  pivot_longer(-c(ID,data), names_to = "Items", values_to = "Correct") %>%
  group_by(data, Items)%>%
  summarise(mean_Correct = mean(Correct)) %>%
  mutate(Items = factor(Items, levels = item_order)) %>%
  ggplot(aes(x = Items, y = mean_Correct)) +
  facet_grid(~data) +
  coord_flip() +
  geom_point() +
  theme_classic()
```

| Proportion of correct responses by item between datasets |
|----------------------------------------------------------|
| <img width="764" alt="Screenshot 2025-03-28 at 8 15 39 PM" src="https://github.com/user-attachments/assets/8b6b933e-e7b0-429c-9010-ff8a68209451" /> |

We can see that in **dataset1** mean proportion responses by items are very similar to each other- there is very little variability in responses and it seems to be restricted between maybe 45 and 55. For **dataset2**, we see mean responses vary greatly from 50%, with earlier items being larger than 75% and later items smaller than 25%, thus showing much greater variability in responses. 

## Part 3: Running an Item Response Theory (IRT) Model

  



