# Overview
Here we will generate two datasets, one that was designed to produce good Graded Response Model (GRT) estimates and another that was designed to produce bad ones. We will cover running the GRT models, describing the estimates, what they represent and what to look out for, and end with the produced theta values.

## Step 1: Generating the data
We will be generating two datasets, each with 500 observations and 30 items. The observations are meant to represent unique subjects, thus subjects only have data collected from them for the 30 items only once. No NAs have been coded into the dataset, but this should still work with datasets that do have NAs. Each item has three unique responses (0, 1, 2), in which the responses are ranked, this is what the GRM model is appropriate. One dataset is pr

```
# Load required packages
library(ltm)
library(mirt)
set.seed(123)

# 1. Generate two datasets
n_subjects <- 500
n_items <- 30
response_levels <- c(0, 1, 2) # Never, Sometimes, Often

# Good dataset: Well-separated difficulties, high discrimination
good_discrimination <- runif(n_items, 1.5, 2.5) # High discrimination
good_difficulties <- matrix(0, n_items, 2)
for (i in 1:n_items) {
  b1 <- rnorm(1, -1.5, 0.5) # First threshold, shifted lower
  b2 <- b1 + runif(1, 1.5, 2.0) # Second threshold, larger separation
  good_difficulties[i, ] <- c(b1, b2)
}

good_data <- matrix(0, n_subjects, n_items)
for (i in 1:n_subjects) {
  theta <- rnorm(1, 0, 1) # Subject ability
  for (j in 1:n_items) {
    # Calculate cumulative probabilities (P(response >= k))
    p1 <- 1 / (1 + exp(-good_discrimination[j] * (theta - good_difficulties[j, 1])))
    p2 <- 1 / (1 + exp(-good_discrimination[j] * (theta - good_difficulties[j, 2])))
    # Ensure proper ordering: p2 <= p1
    p2 <- min(p1, p2)
    # Calculate category probabilities: P(0), P(1), P(2)
    probs <- c(1 - p1, p1 - p2, p2)
    # Validate and normalize probabilities
    probs <- pmax(probs, 0) # Ensure non-negative
    probs <- probs / sum(probs) # Normalize to sum to 1
    good_data[i, j] <- sample(response_levels, 1, prob = probs)
  }
}
good_data <- as.data.frame(good_data)
# Change the order of items from easiest to hardest
good_data_rank <- names(sort(colSums(good_data)))
good_data <- good_data[,good_data_rank]
colnames(good_data) <- paste0("Item", 1:n_items)

# Bad dataset: Poorly separated difficulties, low discrimination
bad_discrimination <- runif(n_items, 0.3, 0.8) # Low discrimination
bad_difficulties <- matrix(0, n_items, 2)
for (i in 1:n_items) {
  b1 <- rnorm(1, 0, 0.3) # First threshold, tightly clustered
  b2 <- b1 + runif(1, 0.2, 0.4) # Second threshold, minimal separation
  bad_difficulties[i, ] <- c(b1, b2)
}

bad_data <- matrix(0, n_subjects, n_items)
for (i in 1:n_subjects) {
  theta <- rnorm(1, 0, 1) # Subject ability
  for (j in 1:n_items) {
    # Calculate cumulative probabilities (P(response >= k))
    p1 <- 1 / (1 + exp(-bad_discrimination[j] * (theta - bad_difficulties[j, 1])))
    p2 <- 1 / (1 + exp(-bad_discrimination[j] * (theta - bad_difficulties[j, 2])))
    # Ensure proper ordering: p2 <= p1
    p2 <- min(p1, p2)
    # Calculate category probabilities: P(0), P(1), P(2)
    probs <- c(1 - p1, p1 - p2, p2)
    # Slightly boost probability of 1's without fully fixing the problem
    probs[2] <- probs[2] + 0.05  # Add a small bump to category 1
    probs <- pmax(probs, 0)       # Ensure non-negative
    probs <- probs / sum(probs)   # Normalize to sum to 1 again
    bad_data[i, j] <- sample(response_levels, 1, prob = probs)
  }
}
bad_data <- as.data.frame(bad_data)
# Change the order of items from easiest to hardest
bad_data_rank <- names(sort(colSums(bad_data)))
bad_data <- bad_data[,bad_data_rank]
colnames(bad_data) <- paste0("Item", 1:n_items)
```

## Step 2: Visualizing the Data Before Running the Model
It is always good practice to visualize the data before running a model, to understand exactly what makes these datasets different. In our case, the dataset becomes much more meaningful if we obtain the proportion of responses (0, 1, 2) for each item. This will tell us whether a) there is good variety in the responses choses and b) which items are essentially easier than others. 

```
item_orderd <- paste0("Item",30:1)


sapply(good_data, function(x) table(x)) %>%
  data.frame() %>%
  sapply(function(x) prop.table(x)) %>%
  data.frame() %>% 
  mutate(Scores = 0:2) %>%
  pivot_longer(-Scores, names_to  = "Items", values_to = "Proportion") %>%
  mutate(Scores = factor(Scores, level = c("2","1","0")),
         Items = factor(Items, level = item_orderd)) %>%
  ggplot(aes(x=Items, y=Proportion, fill=Scores)) +
  geom_bar(stat="identity") +
  coord_flip() +
  theme_classic() +
  scale_fill_brewer(palette="Dark2") +
  labs(title = "Proportion of Response Across Items (Good Data)") 


sapply(bad_data, function(x) table(x)) %>%
  data.frame() %>%
  sapply(function(x) prop.table(x)) %>%
  data.frame() %>% 
  mutate(Scores = 0:2) %>%
  pivot_longer(-Scores, names_to  = "Items", values_to = "Proportion") %>%
  mutate(Scores = factor(Scores, level = c("2","1","0")),
         Items = factor(Items, level = item_orderd)) %>%
  ggplot(aes(x=Items, y=Proportion, fill=Scores)) +
  geom_bar(stat="identity") +
  coord_flip() +
  theme_classic() +
  scale_fill_brewer(palette="Dark2") +
  labs(title = "Proportion of Response Across Items (Bad Data)")
```

| Plot (Good Data) | Plot (Bad Data) |
|------------------|-----------------|
|  ![Screenshot 2025-04-28 at 3 53 38 AM](https://github.com/user-attachments/assets/2d970431-c6fa-487c-95a2-9169fdc408de) |  ![Screenshot 2025-04-28 at 3 54 10 AM](https://github.com/user-attachments/assets/07e73ffc-daaf-4218-b230-a22545f5cd61) |

**Good Data Plot**: We have pretty good variation for all response types (0,1,2) and we can clearly see that from item 1 to item 30 that scores are becoming higher. This shows that there is some reasoning to the order of these items (if that even matters) and that it seems to capture difficulty well (aka distinguish between easy and hard items).

**Bad Data Plot**: The biggest and most notable issue with this dataset is that response 1 does not seem to be used to the same extent as the other two responses (0,1). This is problematic for a variety of reasons, mainly because we want some variation in proportion of different responses across items and it does not make sense for the two more extremes (0, 2) to be more frequent than a response in the middle ground (1) for all items like this. Lastly, the proportions between responses for 0 and 2 across items is also very similar, making it difficult to determine which items can better capture more difficulty than less.

## Step 3: Running the Model
We will now run the same model on the two datasets (`good_data` vs `bad_data`). The `grm()` function produces the outputs from a GRM model. Additionally the arguments `constrained = FALSE` allows for each item to have their own discriminations (we assume they vary across items), `Hessian = TRUE` produces a Hessian matrix which is needed to calculate standard errors, and `control = list(iter.max = 200)` changes the default iteration number from 100 to 200. 

```
good_grm <- grm(good_data, constrained = FALSE, Hessian = TRUE, control = list(iter.max = 200)) # Set Hessian to TRUE to have vcov() work
bad_grm <- grm(bad_data, constrained = FALSE, Hessian = TRUE, control = list(iter.max = 200))
```

## Step 4: Visualizing the Outputs Through WriteMaps
"Wright Maps' are one way to visualize the estimates of your model. From looking at the following tutorials on Wright Maps ([R-bloggers](https://www.r-bloggers.com/2020/04/wrightmap-tutorial-1/), [writmap.org](https://wrightmap.org/tutorial03.html)), there are two main input arguments, which are the theta values and the difficulty estimates (aka thresholds). Thus we can use our model in conjunction with the `coef()` and `factor.scores()` function to obtain these values for the Write Map. 
```
# Good dataset
good_params <- coef(good_grm, simplify = TRUE)
good_thresh_est <- good_params[, c("Extrmt1", "Extrmt2")]
good_discrimination_est <- good_params[, "Dscrmn"]
good_theta <- factor.scores(good_grm, resp.patterns = good_data, method = "EAP")

# Bad dataset
bad_params <- coef(bad_grm, simplify = TRUE)
bad_thres_est <- bad_params[, c("Extrmt1", "Extrmt2")]
bad_discrimination_est <- bad_params[, "Dscrmn"]
bad_theta <- factor.scores(bad_grm, resp.patterns = bad_data, method = "EAP")

library(WrightMap)

# Change var name to make the plot prettier
colnames(good_thresh_est) <- c(1,2)
colnames(bad_thres_est) <- c(1,2)

# Create Wright map for good_grm
wrightMap(
  thetas = good_theta$score.dat$z1,  # Person abilities
  thresholds = good_thresh_est,  # Item thresholds (Extrmt1, Extrmt2)
  main.title = "Wright Map for Good Dataset",
  show.thr.lab = TRUE,  # Show threshold labels
  thr.sym.pch = 1:2,  # Different symbols for Extrmt1, Extrmt2
  thr.sym.cex = 1.2  # Symbol size
)

# Create Wright map for bad_grm
wrightMap(
  thetas = bad_theta$score.dat$z1,  # Person abilities
  thresholds = bad_thres_est,  # Item thresholds (Extrmt1, Extrmt2)
  main.title = "Wright Map for Bad Dataset",
  show.thr.lab = TRUE,  # Show threshold labels
  thr.sym.pch = 1:2,  # Different symbols for Extrmt1, Extrmt2
  thr.sym.cex = 1.2  # Symbol size
)
```
| Wright Map (Good Dataset) | Wright Map (Bad Dataset) |
|--------------------------|---------------------------|
|  ![Screenshot 2025-04-28 at 1 49 44 PM](https://github.com/user-attachments/assets/4f9cc762-b6dc-438d-9fec-88ee7ce0ce28) |  ![Screenshot 2025-04-28 at 1 50 14 PM](https://github.com/user-attachments/assets/162977e1-fc18-499b-a924-bbec275df6be) |

The Wright Maps show you information about the distribution of theta values and the **threshold** parameters for each item. The thresholds are in the units of theta (aka the latent construct) and they represent where in theta a subject has a 50% probability of choosing either a response or the response that comes next sequentially. The signs can represent how easy or difficult it is, with negative or lower numbers representing easier items. This is consistent with our dataset since we see in the previous section people score higher for later items than earlier ones. So in typical assessment where we expect items to get more difficulty as the test continues, we would expect the opposite pattern for both the data and the Wright Maps. 

**Wright Map (Good Dataset)**: Starting with the distribution of theta values (left side of the plot), it looks a bit skewed and a bit off. Typically we want to see a nice normally distribution of theta values, however here we have a bit of a weird plateau in the middle and the tails also look off. This can indicate that there might be some problems with the dataset or the model. Switching to the right side of the plot, this represents the thresholds where someone has a 50% chance of picking one response or its next neighbor. First we can clearly see that category 2 (50% probability of choosing 1 or 2) is consistently higher than category 1 (50% probability of choosing 0 or 1), which is good because it shows that the different levels within items are able to capture variability and that values do represent different and unique information. As mentioned, since the values represent theta, they can be interpreted to indicate difficulty, with lower thresholds representing higher performance and therefore easier items. Here we see that this threshold is decreasing consistently for category 1 and category 2, and that there is no overlap between the two at all. A good spread is also capture collectively, which seems to range between -2.5 and 1.75.   

**Write Map (Bad Dataset)**: Here we see some distinctions between the output and that of the Good Dataset. Interestingly, the distribution of the theta values look pretty good, so that is something that this dataset beats the good dataset in. However, we can clearly see issues with the thresholds for category 1 and 2 across the items. We see that there the distinction between thresholds is not as clear, where there is much more variability and in some cases the difference is pretty minimal (ex: item 28). It seems that the inconsistencies in the estimates is coming from category 2, we see that these values tend to increase and decrease across different items but this is more consistent for category 1. The spread of scores is not covered as well, with a range of -1 to 1.5, also unsure if this is a problem but there are items where their thresholds for category 1 are positive and thresholds in items where their threholds for category 2 are below 0, which could indicate problems. 

