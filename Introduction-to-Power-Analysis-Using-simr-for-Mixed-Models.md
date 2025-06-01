# Overview
This following wikipage will be closely following the examples to run a power analysis on mixed models using simr. These examples are directly from "SIMR: anR package for power analysis of generalized linearmixed models by simulation" by Peter Green and Catriona J. MacLeod (2016).

## Data
We will be using the data that comes with the `simr` package. It is called 'simdata'. It is comprised of 4 variables (y,x,g,z) and has 30 observations. The outcome of interest is `z`, which represents the number of birds counted for a particularly study year (`x`) at one of three study sites (`g`). Since the outcome is count data, we will be using a Generalized Linear Mixed Model (GLMM) with a Poisson distribution. To run the model, we will be using the `glmer()` function from the 'lme4' package and will also load the 'lmerTest' package to view the significant testing for the fixed effects.

```
# load in packages
library(tidyverse)
library(ggplot2)
library(lme4)
library(lmerTest)
library(simr)

ggplot(simdata,aes(x=x,y=z)) +
  geom_point(size = 1) +
  geom_smooth(method = "lm", se = F, color = "black") +
  facet_grid(~g) +
  theme_classic() +
  labs(x = "Study Year",
       z = "Number of bird observations",
       title = "Number of bird observations over 10 years at three study sites")
```

| Visualizing our data Plot| `glimpse()` on the data |
|--------------------------|-------------------------|
| ![Screenshot 2025-05-31 at 2 24 35 AM](https://github.com/user-attachments/assets/3d857c72-d869-4724-aab9-59a155d411eb) | <img width="521" alt="Screenshot 2025-06-01 at 4 46 13 PM" src="https://github.com/user-attachments/assets/95f961f7-8ce1-40cd-bf67-fb3340292fb2" /> |

- Here we can see the relationship between the number of birds observed across 10 years at the three study sites. We can see that the relationship is negative for all three sites, but it also looks like there might be an interaction since the slope is much steeper at cite c. Additionally, for each study site, one observation of the number of birds is reported- there is no missing data. Therefore, there are a total of 10 observations per site, for a total of 30 observations. 

## Running the model
```
# Run a Poisson mixed effects model (g is group, they have their own intercept)
model1 <- glmer(z~x + (1|g), family="poisson",data = simdata)

# View model output
summary(model1)
```
| Original Model Output |
|-----------------------|
| ![Screenshot 2025-05-31 at 2 27 47 AM](https://github.com/user-attachments/assets/bc06c5ce-e4a7-461a-8d7a-57885282949c) |

- From this model we can see that there are 30 observations as would be expected. 
- There is only one predictor in the model, which is `x` and we see that it's estimate is -0.11481 (p < .01)
- This means that for every one unit increase in time, we would expect bird observations to decrease by 0.11481
- We can also see the variance of the cluster (g) random effects (var = .08345)

## Model Manipulation
Because the effect above of x is pretty noticeable, using it will not make good practice for how to simulate data needed to reach a sample size of sufficient power. Therefore, we can cheese this by overwriting the effect of 'x' into something weaker using the `fixef()` function

```
# Overriding the fixed effect of the model
fixef(model1)["x"] <- -0.05

# View model output
summary(model1)
```

| Manipulated Model Output |
|--------------------------|
|![Screenshot 2025-05-31 at 2 27 08 AM](https://github.com/user-attachments/assets/87af63d9-f33a-4e0b-8137-c7039c900236) |

- Now we see that the estimate of 'x' has been changed from -0.11481 (p < .01) to -0.05 (p = .21)
- We can use this output from the model to now simulate data
- However, first let's run a power analysis to see what the current power of this fixed effect is

## Running a power analysis
Running a power analysis for mixed models is very straightforward when using the `powerSim()` function. It uses Monte Carlo simulations. Essentially, you provide this function with your model estimates (like the one we have with a weakened x estimate) and it will tell you what the power for that fixed effect is. By default, since our model has one predictor, it will just run a power analysis for that one predictor.
```
# Running a power analysis (Monter Carlo simulations)
powerSim(model1)
```
| Modified Model 1 Power Simulation Output |
|------------------------------------------|
| ![Screenshot 2025-05-31 at 2 39 40 AM](https://github.com/user-attachments/assets/d34912fa-4826-4b0f-8497-0e7ad5eacef6) |
- Okay so right now, with 30 observations, the power analysis tells us that the power to find an effect for x with an unstandardized slope of -0.050 is 32.90%. This means that from 1000 data simulations (default), 32.90% of them were able to find 'x' as a significant predictor while 67.10% were unable to. Overall this is bad because in research it is practice to detect 80%. 

## Increasing the Sample Size for X (fixed effect)
What we can do now is use the `extend()` function to *increase* the sample size for the model. It works by specifying if we want the fixed effect or the random effect to have its sample size be overwritten to something else. For example, our current sample size is 30 observations because we have 10 time points (x) at three study sites (g). What we can do is change that value 10, to another number and then rerun the power analysis. In our case, we will change the value 10 to 20, and then see what it does. In terms of data interpretation, this means what would our power for finding and effect of x on z, if we collected information on bird for 20 years at each study site instead of 10. Therefore, this would increase our sample size from 30 to 60!

```
# Increasing the sample size
model2 <- extend(model1, along="x", n=20) 
powerSim(model2)
``` 

| Increasing X Model Sample Size Power Simulation Output | `Extend()` Creates a New Model | 
|--------------------------------------------------------|--------------------------------|
| ![Screenshot 2025-05-31 at 2 50 49 AM](https://github.com/user-attachments/assets/c9afb294-e82e-4517-a7d8-3dce56bfb0b6) | ![Screenshot 2025-05-31 at 2 51 38 AM](https://github.com/user-attachments/assets/82dd40f4-b7ac-4944-97c9-d823dcab9b5c)|

- Here we see that by *increasing* the sample size of X from 10 observations for each study site to 20, we had a drastic increase in power from 32.90% to 95.20%. 
- I also want to make the point that using `extend()` does increase the sample size of the original model, but its output is a new model!
- Annoyingly, when you use the `summary()` function on the new model, it will still print out that there are 30 observations within it, but that is not true, and we can prove it by using the `getData()` function. 

```
glimpse(getData(model1))
glimpse(getData(model2))
```

| Modified Sample Size Saved Within the glmerMod Model |
|------------------------------------------------------|
| ![Screenshot 2025-05-31 at 3 00 15 AM](https://github.com/user-attachments/assets/5931b16b-cdcd-44d6-8029-a5e1c8dcf433) |

```
new_data <- getData(model2)

ggplot(new_data,aes(x=x,y=z)) +
  geom_point(size = 1) +
  geom_smooth(method = "lm", se = F, color = "black") +
  facet_grid(~g) +
  theme_classic() +
  labs(x = "Study Year",
       z = "Number of bird observations",
       title = "Number of bird observations over 10 years at three study sites")
```

We can also visualize exactly what this is doing and it is kinda trippy. It looks like it just copied and pasted the same values of the outcome (z) and increased the number of Study Years from 10 to 20.

| Visualizing the Simulated Data by Increasing X Sample Size |
|------------------------------------------------------------|
| ![Screenshot 2025-05-31 at 3 03 34 AM](https://github.com/user-attachments/assets/d7d82c47-a1f9-47e6-a0a1-6b566737f5bb) |

Going back to the power analysis, since our power is very high for the model we created (model2), we can essentially use now the `powerCurve()` function, and it will generate the sample sizes for x, in increasing order and ending on 20, which is the largest value we inputed for `extend()`, thereby giving us an idea of what sample size is required to reach different power values. Specifically, we are interested in finding the row that has a power value slightly larger than 80% and then noting what sample size that requires (on the left side)

```
# Identifying the minimum sample size required (generate an over powered model, then use powerCurve on it!)
pc2 <- powerCurve(model2)
print(pc2)

# Plotting the power curve (represents the same information as the table)
plot(pc2)
```

| Printing `powerCurve` for model2 | Plotting `powerCurve` for model2 |
|----------------------------------|----------------------------------|
| ![Screenshot 2025-05-31 at 3 10 39 AM](https://github.com/user-attachments/assets/be3a92b7-e948-44ec-b046-94b8aeded3c8) | ![Screenshot 2025-05-31 at 3 11 28 AM](https://github.com/user-attachments/assets/610db902-ab7d-4099-a405-088bafac8ac9) |

- The table and plot from above are both saying the same thing, when X reaches a sample size of 16, we will be at 80% power.

## Increasing the Sample Size for g (the number of clusters)
The previous section was one approach to identify the sample size needed for a fixed effect to find a power value of 80%. This required 1) increasing the size of the sample in the model using `extend()`, 2) generating a power analysis to identify that the new model has a power value greater than 80%, and 3) use the `powerCurve()` to know at what sample size 80% power is met. This, however, was done for cases where it makes to increase the sample size of the fixed effect. In reality, and in the context of this dataset, it would not make sense to continue data collection by another 6 years (16 years = 80.10% power) just to have enough power. Another approach and probably the most popular would be to obtain the power of simulated data where the number of clusters were increased, so in this case the number of study sites. We can do this using the function `extend()` again but this time we will specify 'g' in 'along'. The concept of 'n' is the same, by setting it to 15 we are generating data as if we had collected data from 15 sites instead of 3, which will increase our sample size from 30 to 150! 

```
model3 <- extend(model1, along = "g", n=15)
powerSim(model3)
``` 
| Increasing G Model Sample Size Power Simulation Output |
|--------------------------------------------------------|
| ![Screenshot 2025-05-31 at 3 19 38 AM](https://github.com/user-attachments/assets/863b8644-baa9-4f54-ace5-e64b7a42ccc5) |

- Above we see that by simulating data for 15 study cites instead of 3, that it produce a power for the fixed effect that is pretty high (91.80%) and much higher than 80%.
- Below using the `getData()` function we can confirm that the sample size was increased as we would expect.

```
glimpse(getData(model1))
glimpse(getData(model2))
```

| Modified Sample Size Saved Within the glmerMod Model |
|------------------------------------------------------|
| ![Screenshot 2025-05-31 at 3 22 26 AM](https://github.com/user-attachments/assets/970cfce1-01ab-442d-885d-5fdd91b9a9c1) |

```
# Identifying the minimum sample size required (generate an over powered model, then use powerCurve on it!)
psc3 <- powerCurve(model3, along="g")
print(psc3)

# Plotting the power curve (represents the same information as the table)
plot(psc3)
```

| Printing `powerCurve` for model3 | Plotting `powerCurve` for model3 |
|----------------------------------|----------------------------------|
| ![Screenshot 2025-05-31 at 3 25 29 AM](https://github.com/user-attachments/assets/3ef418f3-f34d-4fb8-ade1-9bfe948947f2) | ![Screenshot 2025-05-31 at 3 26 14 AM](https://github.com/user-attachments/assets/2a1e7b03-f1ad-49b6-b082-2daa9771fe19) |

## Increasing the Sample Size by Adding Repeated Measures
Will finish this on a later date- it is not important to know right now. 
