# Overview
This wikipage is going to cover how to run a simple and multiple regression in R using matrix algebra. The goal is to have a better understanding of what is occurring 'under the hood' of functions like `lm()`. We will be emphasizing how to create matrices, how to multiply them and what that entails, how to calculate fitted values and errors, how to take the errors and use that information to calculate the residual standard error and the standard errors for each of the estimated parameters.

# Part 1: Simple Regression
- Simple regression is when we have two variables in our regression model, one predictor (continuous) and one outcome (continuous). This model will take the number of observations we have (sample size) and then use that to estimated two parameters, the y-intercept and the slope that tells us the predicted relationship between X and Y. 
- To run a simple regression, we would generally use the `lm()` function available in base R. While this approach in conjunction with the `summary()` function tells us everything we would need to know- there is very little to be learn with the exception of just remembering what some of the information means. 
- By taking the time to learn how to run a multiple regression using matrix algebra, we can get a better sense of what is going on and then use that knowledge when working with more complicated models.
- However, we need to first cover exactly what makes matrix algebra useful!
    1. **Sum of all elements:** Let's start by having a vector of numbers and a vector of 1's that has the same dimensions. We take our vector and transpose it (make it lay down) and then post multiply it to the vector of 1's. What this does is generate one value, which is the **sum of all elements** of the vector. How does this work? Essentially you are taking the elements between the vectors that correspond with each other and multiplying them together. This is done for each corresponding pair and then all of those produces get summed together to produce a scalar. Since we are multiplying by the value one, essentially it just generates the sum value.
    2. **Sum of squares:** Now let's take that same vector, transpose it, and multiply it by itself, this creates the **sum of squares** (self cross-product). This is because each corresponding pair is essentially the same number, and it being multiplied by itself is the square, so this occurs for all pairs and then they get summed into one value, which is the sum of squares.
    3. **Cross-Product:** Now let's take that same vector but this time multiplying it by a different vector that is not made up of all 1's. What we have in this case is the **cross-product**, which we can think of as like the covariance without centering the variables. Essentially, we are getting a measure of how the two variables vary together when you think about it. While it does not have sum in the name, it is a sum of like an uncentered covariance between the two!
    4.  **Design Matrix Cross-Product**: Okay now we should discuss the **design matrix**, which is basically the matrix that holds a vector of the predicted values (for a simple regression it is just one variable) and a vector made up of only 1's. We can take the **cross-product** (self-cross product I think) and basically what this does is compute two variances, one for the 1's and one for the other vector. The variance for the 1's is basically the sum of all 1's in that vector and the variance of the other vector is just the sum of squares for the self cross-product. These values are on the diagonals. Of the diagonals we will have the covariance, which in this case is just the sum of the values of the vector. **Bonus:** In multiple regression when we have more than one predictor, the matrix will be larger than a 2 x 2 and the bottom right part is called the **sum of squares and cross-products (SSCP)** of all the predictors (Keep in mind when we throw the words variance and covariance here this is in response to non centered variables- so they are a little bit different).
    6. **Design Matrix and Outcome Cross-Product:** When we multiply the transpose of the design matrix by the variable we are trying to predict (outcome), which is part of the equation to calculate the beta estimates, this produces a 2 x 1 matrix with the **sum** of the outcome and the covariance between the uncentered predictor and outcome. 
    7. **Inverse of the Design Matrix Cross-Product:** This part gets a bit tricky but basically, we are using information from the the outcome and our design matrix to come up with or **solve** the beta coefficients. We can think of this algebraically as $`\hat{\mathbf{b}} = \frac{\mathbf{y}}{\mathbf{X}}`$. But we see that there is a huge problem, and that is that we **cannot divide matrices**. Instead, we can use a shortcut, which is to find the inverse of the matrix and multiply it by that. In scalar terms, the inverse of like taking the value 5, dividing it from 1 (aka 1/5) and then multiplying by that. However, the catch is that this needs to be done to the cross-product of the design matrix and not the design matrix itself. So we end up doing the following: $`\mathbf{X}'\mathbf{y} = \mathbf{X}'\mathbf{X}\hat{\mathbf{b}}`$, which then turns into  $`\hat{\mathbf{b}} = (\mathbf{X}'\mathbf{X})^{-1} \mathbf{X}'\mathbf{y}`$. Essentially we are like dividing the $`\mathbf{X}'\mathbf{y}`$ from the side where the beta estimates are, which is why it appears on the other side of the equal sign with an exponent to the negative 1. 


- Now that we have familiarized ourselves with the process of matrix algebra, we can discuss how to use it to run a simple regression. First we need to learn the simple equation that the outcome is equal to the design matrix times the beta coefficients (that we need to solve for) plus error. So the first that we need to do is solve for the beta coefficients, which we can by basically taking our original equation and algebraically isolating the beta estimates, which involves taking the inverse of the cross-product of the design matrix to get it on the other side of the equal sign. After the betas are solved for, we can premultiply them to the design matrix to get our fitted values. The difference between our original outcome and the predicted values produces the residual vector. We can calculate the sum of squares of the residuals by post multiplying the transpose of the residuals by itself and then divide it by the degrees of freedom (number of observations - number of estimated parameters, aka 2). This will produce the error variance which we can take the square root of to calculate the residual standard error. Once we have the error variance, we can post multiply it to the inverse of the cross-product of the design matrix, which basically calculates the variance of the estimates (**variance-covariance matrix**). Finally, taking the square root of this matrix produces standard errors of the beta estimates on the diagonals. After we get the standard errors of the beta estimates, we divide them from the corresponding betas, which give us **t-statistics**. We then use these t-statistics with the degrees of freedom to calculate p-values!! 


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
\hat{\sigma^2} = \frac{\mathbf{e}'\mathbf{e}}{n - 2}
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

**Equation 7: Calculating t-statistics and corresponding p-values **



### Running a Simple Regression in R Using Matrix Algebra

```
# Generate a regression using regular and matrix algebra
# Set up matrices of interest
n <- rep(1, nrow(mtcars))
X <- cbind(n, mtcars$disp) 
Y <- mtcars$mpg

# Solve for the beta estimates
invXtX <- solve(t(X) %*% X)
b.hat <- invXtX %*% (t(X) %*% Y)

# Calculate the fitted values and the errors
Y.hat <- X %*% b.hat
e <- Y - Y.hat

# Calculate sigma^2 (scalar)
df <- nrow(X) - ncol(X)
s2 <- as.numeric(t(e) %*% e / df)
s <- sqrt(s2)

# Calculate the variance-covariance matrix
vcov_mat <- invXtX * s2
se_mat <- sqrt(vcov_mat) # standard errors

# Calculating t statistics and corresponding p values (two-tailed)
tval_1 <- b.hat[1,1]/se_mat[1,1]; p1 <- 2 * (1 - pt(abs(tval_1), df))
tval_2 <- b.hat[2,1]/se_mat[2,2]; p2 <- 2 * (1 - pt(abs(tval_2), df))

# Print out the information that is relative
msg1 <- paste0("Beta estimates are: B0 = ", paste0(round(b.hat,3), collapse = "; B1 = "))
msg2 <- paste0("The error variance is = ", round(s2,2))
msg3 <- paste0("The residual standard error = ", round(s,2))
msg4 <- paste0("The standard errors for the betas are: B0 = ", round(se_mat[1,1],2), "; B1 = ", round(se_mat[2,2],4))
msg5 <- paste0("The t-statistics and p values are: B0 (t = ", round(tval_1,2), "; p = ",round(p1,5),"); ",
                                                  "B1 (t = ", round(tval_2,4), "; p = ",round(p2,5),")")
msg1; msg2; msg3; msg4; msg5
```

| Estimate Calculations Using Matrix Algebra |
|--------------------------------------------|
| <img width="698" height="99" alt="Screenshot 2025-09-29 at 9 55 35 PM" src="https://github.com/user-attachments/assets/753a4bad-3d6c-49d7-8532-19cf7feec9c8" /> |


### Running a Simple Regression in R Using `lm()`

```
# Check againts the model
# Run a regression using mtcars data
mod1 <- lm(mpg ~ disp,  mtcars)
summary(mod1)
```

| Summary Model Output for `lm()` |
|---------------------------------|
| <img width="499" height="326" alt="Screenshot 2025-09-29 at 9 36 17 PM" src="https://github.com/user-attachments/assets/dbb64634-cfdf-43c0-968d-52fbd988f4e3" /> |

# Part 2: Multiple Regression

- All of the information mentioned in **part 1** nicely transfers over to multiple regression. The only thing that changes is the **design matrix**, it now has three or more columns which then means when we solve for the beta estimates that it will match the same number of columns as the design matrix. 
- Literally the code below is identical to the code above with some minor changes to paste the additional estimates, but that's it. 

### Running a Multiple Regression in R Using Matrix Algebra

```
# Set up matrices of interest
n <- rep(1, nrow(mtcars))
X <- cbind(n, mtcars$disp, mtcars$hp) 
Y <- mtcars$mpg

# Solve for the beta estimates
invXtX <- solve(t(X) %*% X)
b.hat <- invXtX %*% (t(X) %*% Y)

# Calculate the fitted values and the errors
Y.hat <- X %*% b.hat
e <- Y - Y.hat

# Calculate sigma^2 (scalar)
df <- nrow(X) - ncol(X)
s2 <- as.numeric(t(e) %*% e / df)
s <- sqrt(s2)

# Calculate the variance-covariance matrix
vcov_mat <- invXtX * s2
se_mat <- sqrt(vcov_mat) # standard errors

# Calculating t statistics and corresponding p values (two-tailed)
tval_1 <- b.hat[1,1]/se_mat[1,1]; p1 <- 2 * (1 - pt(abs(tval_1), df))
tval_2 <- b.hat[2,1]/se_mat[2,2]; p2 <- 2 * (1 - pt(abs(tval_2), df))
tval_3 <- b.hat[3,1]/se_mat[3,3]; p3 <- 2 * (1 - pt(abs(tval_3), df))

# Print out the information that is relative
msg1 <- paste0("Beta estimates are: B0 = ", round(b.hat[1,1],3),
                                 "; B1 = ", round(b.hat[2,1],3),
                                 "; B2 = ", round(b.hat[3,1],3))
msg2 <- paste0("The error variance is = ", round(s2,2))
msg3 <- paste0("The residual standard error = ", round(s,2))
msg4 <- paste0("The standard errors for the betas are: B0 = ", round(se_mat[1,1],2),
                                                     "; B1 = ", round(se_mat[2,2],4),
                                                     "; B2 = ", round(se_mat[3,3],4))
msg5 <- paste0("The t-statistics and p values are: B0 (t = ", round(tval_1,2), "; p = ",round(p1,5),"); ",
                                                  "B1 (t = ", round(tval_2,2), "; p = ",round(p2,5),"); ",
                                                  "B2 (t = ", round(tval_3,4), "; p = ",round(p3,5),")")
msg1; msg2; msg3; msg4; msg5

```

| Estimate Calculations Using Matrix Algebra |
|--------------------------------------------|
| <img width="964" height="96" alt="Screenshot 2025-09-29 at 11 12 41 PM" src="https://github.com/user-attachments/assets/ebc9a113-f85c-45c5-8e0e-16e549e786cf" /> |


### Running a Multiple Regression in R Using `lm()`

```
# Run a regression using mtcars data
mod2 <- lm(mpg ~ disp + hp,  mtcars)
summary(mod2)

```

| Summary Model Output for `lm()` |
|---------------------------------|
| <img width="508" height="347" alt="Screenshot 2025-09-29 at 11 13 21 PM" src="https://github.com/user-attachments/assets/dc4cd2a3-73ad-48fc-aae4-743184100bab" /> |



# Part 3: Run a Simple Regression with a Factor of 2 Levels
- Literally, the code below is identical to the code from **part1**, again nothing changes. The only thing that needs to be checked is that the predictor which is a factor only contains 0's and 1's. If this was a factor with three levels, then that information would need to be inserted into the model as two columns instead of three, indicating the effect for one level and the effect of the other level while the 0's represent the intercept. 


### Running a Simple Regression in R with a 2 Level Factor Using Matrix Algebra

```
# Set up matrices of interest
n <- rep(1, nrow(mtcars))
X <- cbind(n, mtcars$am)  
Y <- mtcars$mpg

# Solve for the beta estimates
invXtX <- solve(t(X) %*% X)
b.hat <- invXtX %*% (t(X) %*% Y)

# Calculate the fitted values and the errors
Y.hat <- X %*% b.hat
e <- Y - Y.hat

# Calculate sigma^2 (scalar)
df <- nrow(X) - ncol(X)
s2 <- as.numeric(t(e) %*% e / df)
s <- sqrt(s2)

# Calculate the variance-covariance matrix
vcov_mat <- invXtX * s2
se_mat <- sqrt(vcov_mat) 

# Calculating t statistics and corresponding p values (two-tailed)
tval_1 <- b.hat[1,1]/se_mat[1,1]; p1 <- 2 * (1 - pt(abs(tval_1), df))
tval_2 <- b.hat[2,1]/se_mat[2,2]; p2 <- 2 * (1 - pt(abs(tval_2), df))

# Print out the information that is relative
msg1 <- paste0("Beta estimates are: B0 = ", paste0(round(b.hat,3), collapse = "; B1 = "))
msg2 <- paste0("The error variance is = ", round(s2,2))
msg3 <- paste0("The residual standard error = ", round(s,2))
msg4 <- paste0("The standard errors for the betas are: B0 = ", round(se_mat[1,1],2), "; B1 = ", round(se_mat[2,2],4))
msg5 <- paste0("The t-statistics and p values are: B0 (t = ", round(tval_1,2), "; p = ",round(p1,5),"); ",
               "B1 (t = ", round(tval_2,4), "; p = ",round(p2,5),")")
msg1; msg2; msg3; msg4; msg5
```

| Estimate Calculations Using Matrix Algebra |
|--------------------------------------------|
| <img width="734" height="100" alt="Screenshot 2025-09-29 at 11 22 25 PM" src="https://github.com/user-attachments/assets/131c9ca1-bea8-4290-b978-3efd720b0e1d" />|

### Running a Simple Regression in R with a 2 Level Factor Using `lm()`

```
# Run a regression using mtcars data
mod3 <- lm(mpg ~ am,  mtcars)
summary(mod3)
```

| Summary Model Output for `lm()` |
|---------------------------------|
| <img width="498" height="327" alt="Screenshot 2025-09-29 at 11 23 02 PM" src="https://github.com/user-attachments/assets/6b6b7681-b3d9-4111-9af8-fcd7e599eeee" /> |
