# Overview

The goal here is to briefly cover information about linear mixed effects models to then build upon that knowledge with generalized linear mixed effects models (GLMM). The following information was taken from [Chapter 5: Introduction to Generalized linear Mixed Models](https://bookdown.org/ks6017/GLM_bookdown3/chapter-5-introduction-to-generalized-linear-mixed-models.html)

## Background

Sometimes data is hierarchical and needs to be analyzed in that way. This means that data collected within groups are more similar to each other than between groups. These correlations need to be taken into account during analyses and cannot be treated as independent. When denoting a two-level clustered or nested outcome, it is good to use *Y* with a subscript indicating the individual observation (*i*) and a subscript that relates to the group (*j*) it is nested in.

$$Y_{ij}$$ 

For predictors (this may differ in other textbooks), use $`X_{ij}`$ to denote covariates that vary at both levels and $`W_{j}`$ to denote covariates that only vary at level 2. 


## Data generation

We will be generating data using the example from the textbook. The code is pretty complex so we will be going step by step to explain what is going on. 
- We start by setting the seed number so the results from above can be replicated in the future
- `J` a value that represents the number of classrooms we want
- `n` this is a fixed value indicating the sample size for each classroom
- `N` Is the total sample size, calculated by multiplying `J` (num of classrooms) and `n` (sample size per classroom) together
- `X` this is a vector of random numbers ranging from 0 to 1 sampled from a uniform distribution with the length of the total sample size `N`
- `j` a vector that took the values from `X` and essentially categorized them by giving each one an integer (ranges 1 - `J`, the total number of classrooms). If the values from `X` are within certain bin specification, then they will all share the same integer value. This vector will be used as an index for the group effect in subsequent code. 
- `sig.alpha.DGP` is a value to represent how spread out we want classroom means to be from each other. Alpha in this contexts relates to the y-intercept from the model, better known as $`B_{0}`$ 
- `sig.eps.DGP` is a value that represents how far are each values from their respective group mean- the larger the value, the more spread out they are. This is why the variable contains 'eps' in the same, signifying epsilon. 
- `alpha` is a vector representing the group means of each classroom. This variable is $`B_{0}`$. 
- `eps` is a vector the same size as the total sample size. This is epsilon ($`\epsilon`$), which represents the level-1 error in the data, or how far are the values from their classroom means.
- `int.coef` this values represents the outcome when all predictors are at 0!
- `x.coef` this values represents how much we expect the outcome variable to increase for every one level unit increase in predictor $`X`$
- `Y` is the outcome variable, calculate from the y-intercept (`int.coef`), the predictor in the model (`x.coef * X`), the effect of the random intercept (`alpha[j]`; $\beta_{0}$) and some level-1 error (`eps`).
- `meanX` is a vector the same length as the total sample size. The code here is a bit tricky. It starts by calculating the mean of the predictor `X` for each group. Then, it takes each mean and repeats it by the number of observations within each group in the order of the group each value is in.
- `meanY` does the same as `meanX` but with the outcome.
- `df` is a data frame that contains the unique ID for each observation (`id`), a unique ID for the grouping variable (`classid`), the predictor variable (`X`), the outcome (`Y`), the mean of X for being in group j (`meanX`), the mean of Y for being in group j (`meanY`).


```
set.seed(2044)
J <- 10  #classrooms
n <- 15  #avg. number of students per classroom
N <- n * J  #total number of records
X <- runif(N)
j <- as.numeric(cut(X, J))  #will assign n-tiles as numbers 1-n
sig.alpha.DGP <- 1.5
sig.eps.DGP <- 0.25
alpha <- rnorm(J, mean = 0, sd = sig.alpha.DGP)  #notice only M values are needed
eps <- rnorm(N, mean = 0, sd = sig.eps.DGP)  #individual level errors
int.coef <- 0
x.coef <- 2
Y <- int.coef + x.coef * X + alpha[j] + eps
meanX <- tapply(X, j, mean)[j]  #for use in plots
meanY <- tapply(Y, j, mean)[j]  #for use in plots

df <- data.frame(id = 1:N, 
                 classid = factor(j), 
                 X = X, 
                 Y = Y, 
                 meanX = meanX, 
                 meanY = meanY)

df %>%
  ggplot(aes(x = X, y = Y, group = classid, color = classid)) + 
  geom_point() + 
  geom_segment(aes(x = meanX - 0.05, y = meanY, xend = meanX + 0.05, yend = meanY))

```

|Visualizing the Plot|
|--------------------|
| <img width="513" alt="Screenshot 2024-12-30 at 5 35 46 PM" src="https://github.com/user-attachments/assets/3de99700-4867-4828-a661-72c24e374fb8" /> |

The takeaway from this graph that represents our data is that children within classrooms (clustered data) tend to perform similar to each other. Thus, we cannot use the standard approach of running OLS to investigate the relationship between X and Y. 


Writing out the equation (how we know it):

$$Y_{ij} = \gamma_{00} + \beta_{1}X_{ij} +u_{0j} + r_{ij}$$

Where:
- $`Y_{ij}`$ = is the outcome variable of *Y* for each individual *i* in group *j* (a vector)
- $`\gamma_{00}`$ = a fixed value representing the 'mean' of the classroom effect
- $`\beta_{1}`$ = a fixed value representing the relationship between X and Y
- $`X_{ij}`$ = the predictor variable X for each individual *i* in group *j* (a vector)
- $`u_{0j}`$ = the deviations of the group effect *j* from the grand mean of the classroom effect
- $`r_{ij}`$ = to the distance each outcome value is from their group (*j*) mean

Writing out the equation in the same notation as the textbook

$$Y_{ij} = X_{ij}\beta + \alpha_{j} + \epsilon_{ij}$$

Where: 
- $`Y_{ij}`$ = is the outcome variable just as we know it
- $`X_{ij}`$ = is the vector of predictor values for each individual *i* in group *j*
- $`\beta`$ = is the fixed value in which the predictor value gets multiple by, just as we know- except it is now placed behind $`X_{ij}`$
- $`\alpha_{i}`$ = represents the effect of the group, we know is as $`\beta_{0j}`$
- $`\epsilon_{ij}`$ = represents the level-1 errors, we know it as $`r_{ij}`$

### Why cant we use OLS?

Now that we are more familiar with the notation in the textbook, we can start discussing why we need a different approach to ordinary least squares (OLS) regression. If we were to use OLS strictly on this data, that would be equivalent to just drawing the best line on the plot above. We would see that this line would be positive, showing that as values of X get larger so the values of Y. We can also see that the impact of $`\alpha_{i}`$ and the errors $`\epsilon_{ij}`$ are weakening the strength. Several issues emerge from ignoring the hierarchical structure in the data, one is related to assumption violations of independence- since scores within classrooms tend to be similar (correlated) to each other. This is problematic since not accounting for this can severely impact the inferences of our results since our standard errors will be a lot smaller than they should be- increasing the risk of type 1 errors. The other drawback is that we lose a lot of information- such as the relationships within classrooms and those between classrooms- there are two main effects to look at- each giving different information about the predictor. 

### Explaining random variables/effects

Obviously the continuous variables we have in our model X and Y are variables that contain random values. This is **not** what we mean when referring to random variables. Instead, this is related to the 'perfect' group means of Y for each group *j*. When I say perfect, I am not referring to the sample means because they are comprised of errors- instead I am talking about the estimated means of the groups, which is essentially $`\beta_{0j}`$ or $`\alpha_{j}`$, which we call the **random effect**. Now it is important to know the distributions of our random effects!

$$\alpha_{j} \sim N(0, \sigma_{\alpha}^2)$$ 

Now this variable is not trying to predict the outcome variable- even though it kinda feels like it does. Instead it takes the variance of the outcome and rearranges it in a way that now we can explain the outcome from either the group level or in the individual level- but the sum of the total variance does not change (in the empty model)!, This is in contrast to **fixed effects** which are constant values added to predictors that are trying to explain the variance (reduce the errors) of the outcome. 

Now then, a model that contains both fixed and random effects is known as a **mixed effect model**! There are other names too like multilevel, random effect, random coefficient, hierarchical.  
  
### Overview of Mixed Effect Model Notation

We will write out an expression to represents scores of children on an exam nested within classrooms

$$Y_{ij} = X_{ij}\beta + W_{j}\delta + \alpha_{j} + \epsilon_{ij} $$

Where:
- $`Y_{ij}`$ = the outcome variable for each student *i* in their respective classroom *j*
- $`X_{ij}`$ = the value of each student *i* in their respective classroom *j* that will be functioning as a predictor
- $`\beta`$ = a fixed effect that represents the expected change in the outcome for every 1 unit increase in the predictor
- $`W_{j}`$ = values characteristic of the classroom they are in (values of the level-2 predictor)
- $`\delta`$ = the fixed effect that represents the expected change in the outcome for every 1 unit increase in the level-2 predictor
- $`\alpha_{j}`$ = the random effect, representing the expected group mean of the outcome for each classroom *j*
- $`\epsilon_{ij}`$ = the error of the level-1 predictor

We also assume that these are the distribution of the random effects, in which there are two in this model
- $`\alpha_{j} \sim N(0, \sigma_{\alpha}^2)`$
- $`\epsilon_{ij} \sim N(0, \sigma_{\epsilon}^2)`$

We also say that the random effects \alpha_{j} and \epsilon_{ij} are independent of each other.

What is nice about these models is that now we can explain the variance from both the the group level and the individual level. 

### Intraclass correlation coefficient (ICC) 

This is a measurement of how much variance is being explain in the group-level. As mentioned, we call $`\sigma_{\alpha}^2`$ is the variance of the group (or cluster) and $\sigma_{\epsilon}^2$ is the variance within the groups. The proportion of variance that is attributed to the groups is the Intraclass Correlation Coefficient (ICC):

$$ICC = \frac{\sigma_{\alpha}^2}{\sigma_{\alpha}^2 + \sigma_{\epsilon}^2}$$


### Expected Values

In OLS, the fitted or predicted values are created from information on the predictors (duh). In other words, the output of the predicted values are conditional on the following:

$$E(Y_{ij}|X_{ij}, W_{j}, \hat{\beta}, \hat{\delta}) = X_{ij}\hat{\beta} + W_{j}\hat{\delta}$$

Essentially the model needs to 'estimate' or come up with fixed values that represent the relationship between the predictor and the outcome while controlling for the effects of the other predictors in the model- that is $`\hat{\beta}`$ and $`\hat{\delta}`$.

In mixed models, we must include essentially the variance component of the groups. This changed the meaning now to the expected value of an individual that belongs to a specific group!

$$E(Y_{ij}|X_{ij}, W_{j}, \hat{\beta}, \hat{\delta}, \alpha_{j}) = X_{ij}\hat{\beta} + W_{j}\hat{\delta} +  \alpha_{j}$$

However, we do not know what $`\alpha_{j}`$ is! But we can estimate it after fitting the model. The prediction of this random effect is know as the BLUP and is defined as:

$$\hat{\alpha_{j}} = E(\alpha_{j}|X_{ij}, W_{j}, \hat{\beta}, \hat{\delta}, \hat{\sigma_{\alpha}^2}, \hat{\sigma_{\epsilon}^2}, Y_{*j})$$

We need to include the variance components into the estimate ($`\hat{\sigma_{\alpha}^2}`$ and $`\hat{\sigma_{\epsilon}^2}`$)! 

### Matrix Algebra

We are now going to contrast the linear approach to that of using matrix algebra. For simplicity, let's use a model that just contains one predictor for the level-1 units.

$$Y_{ij} = X_{ij}\beta + \alpha_{j} + \epsilon_{ij}$$

We can take this and write out the outcome as a distribution:

$$Y \sim N(X\beta, \Sigma) ~ ~ ~ with ~ ~ ~ \Sigma = \sigma_{\alpha}^2ZZ' + \sigma_{\epsilon}^2I_{N}$$

The X represents a matrix with the original values of the predictors in the model- in this case it would just be one column of the predictor values. The matrix will also contain a column on the left, for a total of two columns, in which this column will only be populated with the value 1, representing the y-intercept. The beta part $`\beta`$ represents a matrix with the coefficient of the fixed effects- together X and $`\beta`$ represent the fixed effect portion of the model. $`\Sigma`$ represents the variance covariance matrix of Y!

The variance covariance portion

$$\Sigma = \sigma_{\alpha}^2ZZ' + \sigma_{\epsilon}^2I_{N}$$

captures the variance due to the **random effects**. The first part are the random effects due to the random intercepts, which is present in matrix Z. So you can think of Z being a matrix of 1's and 0's, where each row only has a value of 1 in a column if they belong to that group! The other part of the equation represents the residual errors, in which they are saved as an N x N identity matrix.

We can then sort of simplify the matrix algebra calculations with the following expression

$$Y = X\beta + Z\alpha + \epsilon$$

Where:
- $`Y`$: N x 1 vector of observed outcomes (e.g., test scores, with N individuals)
- $`X`$: N x *p* matrix of fixed effects (with *p* predictors, including the intercept)
- $`\beta`$: *p* x 1 vector of fixed effect coefficients (e.g., the effect of study hours, gender)
- $`Z`$: N x *q* matrix of random effects design (with *q* random effects, such as random intercepts, for each individual/group)
- $`\alpha`$: *q* x 1 vector of random effects (e.g., random intercepts for groups)
- $`\epsilon`$: N x 1 vector of residual errors (individual-level variation)

We can also go back into more detail about the variance-covariance structure

$$Var(Y) = \Sigma = \sigma_{\alpha}^2ZZ' + \sigma_{\epsilon}^2I_{N}$$

Where: 
- $`\sigma_{\alpha}^2`$: Variance of the random effects (e.g., variance in group intercepts)
- $`Z`$: Random effects design matrix (describes group membership)
- $`I_{N}`$: N x N identity matrix (representing independent residual errors)
- $`\sigma_{\epsilon}^2`$: Residual variance (individual-level variability) 

This is an example of what the matrix Z, would look like- which represents group/cluster membership. We will print out an example in R for a Z matrix that represents data from three groups each with three subjects.

```
clust <- factor(rep(1:3, each = 3))
mat <- model.matrix(~-1 + clust)
mat
```

|Example of Z matrix|
|-------------------|
|![Screenshot 2024-12-30 at 7 56 28 PM](https://github.com/user-attachments/assets/30d0c252-aeeb-4837-a5db-b0ebd5ea44db)|

However if we go back to our expression, we need not just Z, but ZZ'. Thus, we need to transpose Z and then multiply that to the matrix Z, which will create this square/block matrix.

```
mat %*% t(mat)
```

|Example of ZZ' matrix|
|-------------------|
![Screenshot 2024-12-30 at 7 58 24 PM](https://github.com/user-attachments/assets/83249375-4812-4f69-aced-e4efc47c1b3b)

This next part is going to be explained through math done by ChatGPT since the textbook glosses over this information!

| Matrix Z| Matrix ZZ' | Variance Covariance Matrix| Simplified Variance Covariance Matrix | Final Matrix |
|---------|------------|---------------------------|---------------------------------------|--------------|
|![Screenshot 2024-12-30 at 8 06 05 PM](https://github.com/user-attachments/assets/fdc47f38-e584-456b-bdb6-09b6549260ba)| ![Screenshot 2024-12-30 at 8 06 32 PM](https://github.com/user-attachments/assets/fc9d0a00-0dd9-49ba-bf47-507d37b61ae4) | ![Screenshot 2024-12-30 at 8 07 37 PM](https://github.com/user-attachments/assets/38231c7a-4053-472e-9590-24854af23dbb) | ![Screenshot 2024-12-30 at 8 09 10 PM](https://github.com/user-attachments/assets/57fc1d4e-aea4-4a38-a92f-2887571723de) |  ![Screenshot 2024-12-30 at 8 10 14 PM](https://github.com/user-attachments/assets/2d20afce-fd8b-432c-b6f2-9003607ed34a) |

Why did we spend so much time just now getting involved in the matrix algebra math? In my opinion, the biggest takeaway is that the identity matrices we are using, in which we have 1's in the diagonal and 0's off the diagonal are telling us that we are assuming that, in the context of the random intercepts, they are NOT correlated with each other and the same with the errors! If by any chance they are, then our fixed effects that follow this math will not be correct!

Anyway to do a quick review of all of this:
- **Fixed effects** ($`X\beta`$): describe the relationship between predictors and outcomes at the population level (shared across all groups)
- **Random Effects** ($`ZZ'\sigma_{\alpha}^2`$): Account for the variability between groups, such as differences in group intercepts/
- **Residuals** (\sigma_{\epsilon}^2I_{N}): Capture individual variability within groups, beyond group-level differences.

When it comes to the compound symmetry assumption of the errors, the variance of each individual's outcome consists of both the group-level variance (random intercept) $`\sigma_{\alpha}^2`$ and the individual level variance $`\sigma_{\epsilon}^2`$. Since all individuals within the same group share the same random intercept, the diagonal elements of $`\Sigma`$ will be the sum of these two variances

$$\sigma_{\alpha}^2 + \sigma_{\epsilon}^2$$ 

The off diagonal elements represent the covariance between individuals of different groups. Since there is no correlation between random intercepts of individuals in different groups (they are independent- we are assuming this), the off-diagonal elements are simply $`\sigma_{\alpha}^2`$, the variance of the random intercept. This means that the random intercept of individuals in the same group is correlated with the random intercept of other individuals in the same group, but there is no correlation between groups. 


To end strongly on this, the diagonal elements represent the **total variance** for each individual, which is the sum of the **between-group variance** $`\sigma_{\alpha}^2`$ and the **within-group variance** $`\sigma_{\epsilon}^2`$. The off-diagonal elements represent the covariance between individuals from different groups, which is just the variance of the random intercepts $`\sigma_{\alpha}^2`$ because the random intercepts are shard within each group but are independent across groups. 

### Model Fit

We can now fit the model to see how well it was able to uncover the structure of the data we simulated.

```
fit <- lmerTest::lmer(Y ~ X + (1 | classid), data = df)
summary(fit)
```

|Model Output|
|------------|
|<img width="626" alt="Screenshot 2024-12-30 at 9 35 30 PM" src="https://github.com/user-attachments/assets/77026945-6316-4ab8-a9db-48393ebdfb91" />|


### Interpretation of the results

Fixed effects:
- The fixed effect estimated for the intercept of -0.3 with a p-value 0.66; the DGP value is 0
- The fixed effect estimated the slope on X of 2.32 with p-value 0; the DGP value is 2
- The confidence interval surrounding our estimate of the X effect is (0.89, 3.83), which easily contains the true value

Variance Components:
- The estimates standard deviation for the random effects is $`\hat{\sigma_{\alpha}}`$ = 1.71; the DGP value is 1.5
- The estimated standard deviation for the individual-level error is $`\hat{\sigma_{\epsilon}}`$ = 0.26; the DGP value is 0.25
- There are no standard errors associated with these variance components (and if they were reported, they would not be used in the manner to which you are accustomed).
- Estimates (really predictions, in this contexts) of each $`\alpha_{j}`$ are labeled "BLUP" and given in the table below, with the DGP generated values as well

```
alphas <- lme4::ranef(fit)
tbl <- data.frame(j = 1:J, BLUP = alphas$classid$`(Intercept)`, DGP = alpha)
knitr::kable(tbl, digits = 2) 
```

|BLUB and DGP Comparison|
|-----------------------|
| <img width="173" alt="Screenshot 2024-12-30 at 9 42 30 PM" src="https://github.com/user-attachments/assets/24fd3617-0e66-4c52-9997-5ca03bdbdfcf" />  |

- The `ranef()` function is awesome, it is what prints out the estimated $\alpha_{j}$ for each group!


Residuals:
- Since we can predict these BLUPS for the $`\hat{\alpha_{j}}`$ after estimating the model, this implies there are two types of residuals.
    - Group level: the $`\hat{\alpha_{j}}`$
    - Individual level: $`\hat{\epsilon_{ij}} = Y_{ij} - (X_{ij}\hat{\beta} + \hat{\alpha_{j}})`$. Note that in more complex random effects models, we could have more random effects (often called random slopes depending on the context). 
    - The BLUPs are predicted values of $`\hat{\alpha_{j}}`$ after fitting the model, and the residuals are estimates of $`\hat{\epsilon_{ij}}`$ after fitting the model and predicting $`\hat{\alpha_{j}}`$.
