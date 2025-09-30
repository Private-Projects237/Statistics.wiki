# Overview
This wikipage is going to cover how to run a simple and multiple regression in R using matrix algebra. The goal is to have a better understanding of what is occurring 'under the hood' of functions like `lm()`. We will be emphasizing how to create matrices, how to multiply them and what that entails, how to calculate fitted values and errors, how to take the errors and use that information to calculate the residual standard error and the standard errors for each of the estimated parameters.

# Part 1: Simple Regression
- Simple regression is when we have two variables in our regression model, one predictor (continuous) and one outcome (continuous). This model will take the number of observations we have (sample size) and then use that to estimated two parameters, the y-intercept and the slope that tells us the predicted relationship between X and Y. 
- To run a simple regression, we would generally use the `lm()` function available in base R. While this approach in conjunction with the `summary()` function tells us everything we would need to know- there is very little to be learn with the exception of just remembering what some of the information means. 
- By taking the time to learn how to run a multiple regression using matrix algebra, we can get a better sense of what is going on and then use that knowledge when working with more complicated models.
- Now let's begin, there are a few formulas that we need to go over. First, we need to write out the equation for a simple regression model (for the population), which is:

**Equation 1: The regression equation**

```math

\mathbf{y} = \mathbf{X}\mathbf{b} + \mathbf{e}

```

Where:
- $`\mathbf{y}`$ = a vector of the outcome (variable we want to predict)
- $`\mathbf{X}`$ = this is the **design matrix**, a matrix that contains a vector of 1's plus the values for predictor X
- $`\mathbf{b}`$ = the beta coefficients for X and the Y-intercept
- $`\mathbf{e}`$ = a vector of the errors (the outcome minus the fitted/predicted values)

The next equation that we need to know is that for the **estimated beta coefficients**, also known as beta hat (coefficient vector).
 
**Equation 2: Calculating the beta estimates**

```math

\hat{\mathbf{b}} = (\mathbf{X}'\mathbf{X})^{-1}\mathbf{X}'\mathbf{Y}

```
Where: 
- $`\hat{\mathbf{b}}`$ = a vector of beta estimates for the model that includes the y-intercept and the slope for X
- $`\mathbf{X}'`$ = the transposed design matrix
- $`(\mathbf{X}'\mathbf{X})^{-1}`$ = the inverse of the **cross-products** (Gram matrix) of the design matrix
- $`\mathbf{X}'\mathbf{Y}`$ = the **cross-products** of X and Y.

**Equation 3: Calculating the predicted values**

```math

\hat{\mathbf{y}} = \mathbf{X}\hat{\mathbf{b}}

```

Where: 
- $`\hat{\mathbf{y}}`$ = a vector of predicted or fitted values

**Equation 4: Calculating the residuals**

```math

\hat{\mathbf{e}} = \mathbf{y} - \hat{\mathbf{y}}

```

Where: 
- $`\hat{\mathbf{e}}`$ = a vector of residuals errors

**Equation 5: Calculating the error variance and the residual standard error**

```math
\hat{\sigma^2} = \frac{\mathbf{e}'\mathbf{e}}{df - 2}
```
```math
\hat{\sigma}= \sqrt{\sigma^2}
```

Where: 
- $\sigma^2$ = The error variance
- $\sigma$ = The residual standard error

**Equation 6: Calculating the variance and standard errors of the beta estimates**
 
```math
\mathrm{Var(\hat{\mathbf{b}})} = \hat{\sigma^2}(\mathbf{X}'\mathbf{X})^{-1}

```
```math
\mathrm{SE(\hat{\mathbf{b}})} = \sqrt{\mathrm{Var(\hat{\mathbf{b}})_{jj}}}

```

Where: 
- $\mathrm{Var(\hat{\mathbf{b}})}$ = The **variance-covariance matrix** of the beta estimates, where on the diagonal are the variances and off the diagonal the covariances.
- $\mathrm{SE(\hat{\mathbf{b}})}$ = The **standard errors** of the beta estimates (on the diagonal)



