# Overview
The goal of this wiki is to follow the guide for fitting a quadratic plateau that is referenced in [Fit quadratic-plateau models in R](https://gradcylinder.org/post/quad-plateau/). We will be discussing the data, nonlinear relationships between the predictor and outcome, and different approaches to model this relationship. 


### Getting to know our data

```
# Load in packages
library(agridat)   # for the data
library(tidyverse) # for data manipulation and plotting and so on
library(nlraa)     # for self-starting models
library(minpack.lm)# for nls with Levenberg-Marquardt algorithm
library(nlstools)  # for residual plots
library(modelr)    # for the r-squared and rmse
library(devtools)  # for sourcing the quad_plateau() function in Method 3

# Load in the Data
cotton <- tibble(x = agridat::cate.potassium$potassium,
                 y = agridat::cate.potassium$yield)

cotton %>% 
  ggplot(aes(x, y)) +
  geom_point(size = 2, alpha = 0.5) +
  geom_rug(alpha = 0.5, length = unit(2, "pt")) +
  scale_x_continuous(breaks = seq(0, 1000, 20)) +
  scale_y_continuous(limits = c(0, 110),
                     breaks = seq(0, max(cotton$y) * 2, 10)) +
  labs(title = paste(
    "Relative yield and soil potassium for", nrow(cotton), "cotton trials"),
    y = "Relative yield (%)",
    x = "Soil Test K (mg/kg)")
```

| Nonlinear relationship between Soil Test and Relative Yield |
|-------------------------------------------------------------|
| <img width="450" height="400" alt="Screenshot 2025-09-19 at 5 23 45 PM" src="https://github.com/user-attachments/assets/28aec8f7-a9d5-4559-b505-e515fdfef3cd" /> |

### The QP Function

```
# a = intercept
# b = slope
# c = quadratic term (curvy bit)
# jp = join point = break point = critical concentration

qp <- function(x, a, b, jp) {
    c <- -0.5 * b / jp
    if_else(condition = x < jp,
            true  = a + (b * x) + (c * x * x),
            false = a + (b * jp) + (c * jp * jp))
}
```
- Here we are making a separate function, where the quadratic formula changes after the **joint point**. We will use this function within the `nls()` function in the next step, having them separate like this makes specifying `nls()` easier. Basically what this code is saying is that the relationship between the predictor and outcome is quadratic (second-order polynomial), and that this relationship changes when the joint point is reached. 

## Method 1: base R
#### Get starting values by guessing
- Using base R, we would need to directly guess the following starting values, which are when the model hits the y-axis (aka the y-intercept), what the slope of the line would be (aka if it's positive or negative and what the rate of change is), and where we think the joint point should be (where the line turns flat).
- For this example we have chosen the following for the starting values:
    - y-intercept = 0
    - slope = 2
    - joint point = 70

```
fit1 <- nls(formula = y ~ qp(x, a, b, jp),
            data = cotton,
            start = list(a = 0, b = 2, jp = 70))

summary(fit1)

# Plotting the predicted values
library(sjPlot)
plot_model(fit1, type = "pred", terms = c("x")) +
  geom_point(data = cotton, aes(x,y), size = 2, alpha = 0.5) +
  scale_x_continuous(breaks = seq(0, 1000, 20)) +
  #scale_y_continuous(limits = c(0, 110),
  #                   breaks = seq(0, max(cotton$y) * 2, 10)) +
  labs(title = paste(
    "Relative yield and soil potassium for", nrow(cotton), "cotton trials"),
    y = "Relative yield (%)",
    x = "Soil Test K (mg/kg)")=
``` 
- How to interpret the parameters from the model?
- Well 'a' represents the y-intercept, 'b' is the linear slope (not quadratic), which is 1.191, and the 86.197 is the joint point ('jp'). However, notice that the model does not tell you what the quadratic slope is. We can derive that tho, by taking the linear slope (1.91) and dividing it by the joint point (86.197) and multiplying that by -0.5, which is -0.5 * 1.91/86.197 = -0.011. 
- **Tip**: You need to guess (not exactly and in some cases it does not need to be reasonable) what the starting points are. ALSO, starting points can actually be kinda far off (like I tested it and chose ridiculous numbers) and the model still works, like even with ridiculous starting points that has almost no effect on the estimates, instead ***you are risking the model failing to converge***!

| Model Summary Output | Fitted Values of the Model Overlaid onto the Original Data |
|----------------------|------------------------------------------------------------|
| <img width="502" height="278" alt="Screenshot 2025-09-20 at 3 59 20 PM" src="https://github.com/user-attachments/assets/02932840-7e2e-4a9b-a39f-df660589e469" /> | <img width="500" height="425" alt="Screenshot 2025-09-20 at 3 57 31 PM" src="https://github.com/user-attachments/assets/d7329ffb-167e-4a91-8edc-db4619ba7b09" /> |

#### Getting starting values by fitting quadratic polynomial
- However, you technically do not have to get the starting values yourself, you can actually make math obtain them for you. So here we just fit a regression line with a polynomial specified, we however need to specify the correct polynomial, which for our purposes we have chosen 2 (a parabola). By doing this we can extract the estimates of the model, which are more accurate starting values than us doing it ourselves. We can just use the `coef()` function to extract the estimates and insert them as starting values into our `nls()` model. As mentioned above, the starting values seem to have little effect on the estimates- but choosing bad starting values increases the chances of your model failing to converge. 

```
# Getting starting values by fitting a quadratic polynomial
quadratic <- lm(y ~ poly(x, 2, raw = TRUE), data = cotton)
start_values <- coef(quadratic)
start_values

# Fit a new quadratic to plateau model using quadratic estimates as starting values
fit2 <- nls(formula = y ~ qp(x, a, b, jp),
            data = cotton,
            start = list(a = start_values[1],
                         b = start_values[2],
                         jp = median(cotton$x)))

summary(fit2)
``` 

- So from what the model estimated, we only care about what is estimated for the intercept and what is estimated for the linear slope. We don't seem to care what the quadratic slope is, which it looks like to be zero. For the joint point we basically just use the median of our predictor- it wasn't really explained why to do this. 
- When we compare the model parameters and their significance, it is almost exactly the same as what we got from when we guess the starting values, and notice that we were off, with the model starting values producing a y-intercept of 45 and a linear slope of 0.72, while we guess 0 and 2.

| Estimated Starting Values + Model Summary |
|-------------------------------------------|
| <img width="593" height="372" alt="Screenshot 2025-09-20 at 4 37 53 PM" src="https://github.com/user-attachments/assets/a33f408b-2eb1-4b1d-ba44-264633a1e079" /> |


## Method 2: `nlraa`
- Another approach is to use "self-start" function that are provided by the 'nlraa' package. There are three functions available, but "one with 4 parameters seems to have issues" (idk what that means). The `SSquadp3()` was designed to parameterized the quadratic term, but since we care more about the joint point, we will use the `SSquadp3xs()` function. 

- This approach literally does all the work for us and we see that the estimates from the model are basically identical to the output of the previous two models. However I did notice that it took an extra iteration to converge. 

```
# Using nlraa; just fit the model
fit3 <- nls(formula = y ~ SSquadp3xs(x, a, b, jp),
            data = cotton)

summary(fit3)
```

## Method 3: Convoluted way
- This is pretty cool, basically the authors created a function called `quad_plateau()`, where all you need to do is specify the dataset, the x and y predictors, and then it runs a quadratic plateau model on your data and returns the estimated beta coefficients along with other model fit related indices. Additionally this function has an argument called plot where if you set it to true it will plot the model.

```
# Use the convoluted approach
devtools::source_url("https://raw.githubusercontent.com/austinwpearce/SoilTestCocaCola/main/quad_plateau.R")

# Run a quadratic to plateau model using quad_plateau
quad_plateau(cotton, x, y)

# use the same function to plot 
quad_plateau(cotton, x, y, plot = TRUE) + theme_classic()
```

| Model Output | Plotting the data |
|--------------|-------------------|
| <img width="343" height="267" alt="Screenshot 2025-09-20 at 5 03 19 PM" src="https://github.com/user-attachments/assets/aa354133-f110-4f29-b81e-5191927942e8" /> | <img width="617" height="476" alt="Screenshot 2025-09-20 at 5 03 43 PM" src="https://github.com/user-attachments/assets/14e22f70-efc0-48de-a181-63b30dab6319" /> |

## Bonus: Quick figure with QP line
- Here is the authors approach to fitting the model line into `ggplot()`. Might as well mention it just in case there are some discrepancies between this approach and using `plot_model()` instead. 

```
cotton %>% 
  ggplot(aes(x, y)) +
  geom_point(size = 3,
             alpha = 0.5) +
  geom_line(stat="smooth",
            method = "nls",
            formula = y ~ SSquadp3xs(x, a, b, jp),
            se = FALSE,
            color = "#CC0000") +
  labs(title = paste(
    "Soil test correlation with quadratic plateau for", nrow(cotton), "cotton trials"),
    y = "Relative yield (%)",
    x = "Soil Test K (mg/kg)")
```

| Plotting the Fitted Line using `geom_line()` and `SSquadp3xs()`|
|----------------------------------------------------------------|
| <img width="500" height="350" alt="Screenshot 2025-09-20 at 5 12 25 PM" src="https://github.com/user-attachments/assets/5a40e67f-cde2-4c8d-9b48-96912949b9b0" /> |
 


