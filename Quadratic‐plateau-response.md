# Overview
This wiki page will be summarizing information from the [Quadratic-plateau response](https://cran.r-project.org/web/packages/soiltestcorr/vignettes/quadratic_plateau_tutorial.html) website, where the focus is on how to use specifically the `quadratic_plateau()` function from the 'soiltestcorr' package. This function is different from the `quad_plateau()` function that we used in the previous example: [Fit quadratic‐plateau models in R](https://github.com/Private-Projects237/Statistics/wiki/Fit-quadratic%E2%80%90plateau-models-in-R). It is important to note there is not much instruction in the actual guide, more like code is provided with a title of information- so nothing too deep.

## Part 1: Fitting `quadratic_plateau()`

- Here we will be using the `quadratic_plateau()` function from the 'soiltestcorr' package to run quadratic to plateau models on soil data. Some of this information should already be familiar to use based on the previous example using the `quad_plateau()` function. Also there are no mention of starting values in this guide because that seems to be fully automated. 

```
# Load in packages
library(tidyverse)
library(ggplot2)
library(soiltestcorr)
library(purrr)

# Load in the dataset
corr_df <- soiltestcorr::data_test

# Plot the data
corr_df %>% 
  ggplot(aes(STV, RY)) +
  geom_point(size = 2, alpha = 0.5) +
  geom_rug(alpha = 0.5, length = unit(2, "pt")) +
  labs(y = "Relative yield (RY)",
       x = "Soil Test Value (STV)")
``` 

- Below we are plotting our data and we can see the nonlinear relationship between the soil test value (STV) and the relative yield (RY). Specifically, it is not just nonlinear but we do see a plateau around 22, showing that the relative yield essentially comes to a stop no matter how much soil test value increases. 

| Nonlinear Relation of Our Data |
|--------------------------------|
| <img width="450" height="375" alt="Screenshot 2025-09-21 at 7 54 34 PM" src="https://github.com/user-attachments/assets/94f9bc68-5ee3-4f75-881d-95133133ab9b" /> |

```
# Fitting a quadratic to plateau model
quadratic_plateau(corr_df, STV, RY, tidy = TRUE) %>% t()
quadratic_plateau(corr_df, STV, RY, tidy = FALSE) 

```

- Above are a couple of ways of running the model- this is pretty straight forward. Let's however quickly touch up on what the variables mean from the output. 
- Honestly, the one that is weird is the `CSTV` variable, which is essentially  x (or the specified predictor) during the plateau. So this is actually one of the most important variables from the output, but it's labeled weird. The 'C' in the name stands for critical. 
- We can fully ignore the confidence intervals provided, which are based on Wald's intervals, since they are not really accurate. Instead, bootstrapping is recommended. 

| Model Output |
|--------------|
| <img width="399" height="326" alt="Screenshot 2025-09-21 at 7 57 43 PM" src="https://github.com/user-attachments/assets/8ae64ae0-54ea-45b5-b681-d277bc9d5a6b" /> |

## Part 2: Fitting the Model To Multiple Datasets
- I don't think it is possible to specify within a model a factor with multiple levels, instead, we need to rerun the model for several datasets. Thus, here are a few ways that we can do this.
- First let's start by creating a dataset with several datasets nested within it.

```
# Multiple fits at once
# Obtain three datasets
data_1 <- data.frame("RY"  = c(65,80,85,88,90,94,93,96,97,95,98,100,99,99,100),
                     "STV" = c(1,2,3,4,5,6,7,8,9,10,11,12,13,14,15))
data_2 <- soiltestcorr::data_test
data_3 <- soiltestcorr::freitas1966 %>% 
  rename(STV = STK)

# Bind the datasets into one
data.all <- bind_rows(data_1, data_2, data_3, .id = "id")

# Plot the data
data.all %>% 
  ggplot(aes(STV, RY)) +
  geom_point(size = 2, alpha = 0.5) +
  geom_rug(alpha = 0.5, length = unit(2, "pt")) +
  facet_wrap(~id, ncol = 3, scales = "free") +
  labs(y = "Relative yield (RY)",
       x = "Soil Test Value (STV)")
```

- Below we can visualize the three datasets, we see that their y-axes are basically around the same, except for dataset 3 we see that values do go above 100. The biggest difference is from the STV, where across the datasets the values themselves are different, like looking at the range. 

| Visualizing the Different Datasets |
|------------------------------------|
| <img width="750" height="340" alt="Screenshot 2025-09-21 at 8 03 53 PM" src="https://github.com/user-attachments/assets/bd956b7f-a61a-49a6-8299-318919cd855e" /> |


```
# Using the map() function to nest the data
data.all %>%
  nest(data = c("STV", "RY")) %>%
  mutate(model = map(data, ~ quadratic_plateau(stv = .$STV, ry = .$RY))) %>%
  unnest(model)

# We can also do the same thing using the group_modify() function
data.all %>%
  group_by(id) %>%
  group_modify(~ quadratic_plateau(data = ., STV, RY))
```

- Below we see the different model outputs, this was done by essentially splitting the dataset by the variable 'id' using the `group_by()` and `group_modify()` function- it is really good. Below I am just showing the parameters that are most interesting for our purposes.  

| Several Model Outputs Each From a Dataset |
|-------------------------------------------|
| <img width="472" height="119" alt="Screenshot 2025-09-21 at 8 09 15 PM" src="https://github.com/user-attachments/assets/919a981d-5125-45f4-a123-96e9174d8b69" /> |

## Part 3: Bootstrapping 

- Due to the fact that we can calculate reliable 95% confidence intervals from the model output, the best thing we can do is using bootstrapping.
- **Bootstrapping** is a technique where we take the original dataset and we choose rows from the dataset at random **with replacement**. This means that we pick an observation to be a part of our sample, and then we put that observation back into the pool of picking the next observation. This means that we can generate datasets where we have redundancy (identical observations) and datasets where not all of the original observations made it into the sampled dataset. Once this bootstrapped dataset is generated, a model is run on it and the estimates are saved. This process is then repeated x number of times. 
- The pro to is that we get a distribution of estimates from the model outputs of generated bootstrapped datasets. With this distribution, we can calculate the 95% CI of it, giving us an idea of precision for our estimates.   

```
# Bootstrapping (resamples data with replacement and runs the model)
boot_qp <- boot_quadratic_plateau(corr_df, STV, RY, n=500) # Only 500 for sake of speed

# Use bootstrapping information to create confidence intervals
quantile(boot_qp$CSTV, probs = c(0.025, 0.5, 0.975))

# Plot the bootstrap information
boot_qp %>% 
  ggplot2::ggplot(aes(x = CSTV))+
  geom_histogram(color = "grey25", fill = "#9de0bf", bins = 10)
```

- Below we can get the output of all the models that were generated through bootstrapping. We can use the `quantile()` function to obtain the 95% confidence intervals. We can also just plot the distribution of the estimated CSTV values. 

- This information alone is not enough to do hypothesis testing, but here we can just get a feel for how bootstrapping works.
 
| Bootstrapped Output (First 10 Rows) | Distribution of 'CSTV' Estimates from Bootstrapping |
|-------------------------------------|----------------|
| <img width="406" height="229" alt="Screenshot 2025-09-21 at 8 33 09 PM" src="https://github.com/user-attachments/assets/720b94ff-56a8-4b1b-9667-e4d80c2a3b6f" /> | <img width="513" height="321" alt="Screenshot 2025-09-21 at 8 39 01 PM" src="https://github.com/user-attachments/assets/0f5852ce-1de5-4b54-8d97-be5ac010e5b9" /> |

## Part 4: Plotting the Results

- We can do something similar with the `quadratic_plateau()` function where we set the 'plot' argument equal to TRUE and a plot with statistics will be plotted for us. 

```
# Use the quadratic_plateau function to generate a plot just as quad_plateau function
data_3 <- soiltestcorr::freitas1966
quadratic_plateau(data = data_3, STK, RY, plot = TRUE)
```

| Quadratic to Plateau Model Plotted |
|------------------------------------|
| <img width="400" height="350" alt="Screenshot 2025-09-21 at 8 45 40 PM" src="https://github.com/user-attachments/assets/3236e18b-68e7-4024-b4e6-dce15f11cc54" /> |

## Part 5: Plotting the Residuals

- Within the same function we can set the argument 'resid' and equal it to TRUE and instead it will give us four plots of the residuals from the model. We can use this information to see if any assumptions were violated by the model. 

```
# Plot the Residuals
quadratic_plateau(data = data_3, STK, RY, resid = TRUE)

```

| Plotted Residual Information |
|------------------------------|
| <img width="600" height="500" alt="Screenshot 2025-09-21 at 8 49 43 PM" src="https://github.com/user-attachments/assets/6f3d5b7a-0448-447c-b789-39a3dec877c7" /> |

