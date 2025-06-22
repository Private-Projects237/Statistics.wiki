# Overview
This wikipage will be testing the capabilities using a Bayesian Generalized Non Linear Multivariate Multilevel model in R through the `brm()` function. 



# Example 1: Simple Regression
We will start easy with a simple regression, where we will estimate the unadjusted effect of a continuous predictor onto continuous outcome. 

### Generate the data
We will simulate data by specifying three population parameters, which the model is going to try and recover. 
```
# Specify population parameters
b0 = 50 # population mean
b1 = 5 # population slope
sigma = 10 # population residual standard error

# Simulate dummy data with the population parameters
n <- 100
hours <- runif(n, 0, 10)
scores <- b0 + b1 * hours + rnorm(n, 0, sigma)
data <- data.frame(scores = scores, hours = hours)

```
| Visualizing our data |
|----------------------|
| <img width="307" alt="Screenshot 2025-06-21 at 2 27 42 PM" src="https://github.com/user-attachments/assets/cb1eb68d-61db-46f5-bfac-bb0d956a3891" /> |

### Run the Models
```
# Frequentist linear regression
lm_mod <- lm(scores ~ hours, data = data)
summary(lm_mod)

# Run a bayesian model
lm_bay <- brm(
  scores ~ hours,  # Same formula as lm()
  data = data,
  family = gaussian(),  # Continuous outcome (default link = identity)
  chains = 4,
  cores = 4,
  seed = 123
)
```


#### Frequentist Approach (Simple Regression Using Linear Algebra)
The frequentist approach will model our outcome with the following formula where three parameters need to get estimated. These parameters are the intercept ($`\hat{\beta_0}`$), the slope of the predictor ($`\hat{\beta_1}`$) and the distribution of the residual standard error ($`\hat{\sigma}`$). They are called **estimates** because they approximate the true population parameters ($`\beta_0, \beta_1,\sigma`$). We can visualize the equation to our data as the following (this is the population equation):
```math
y_i = \textcolor{red}{\beta_0} + \textcolor{red}{\beta_1} * x_i + \epsilon_i 
```
```math
\mathrm{where} \epsilon \sim N(0, \textcolor{red}{\sigma})
```

We can use formulas to calculate each one. We first start with the slope ($`\hat{\beta_1}`$), then move to the intercept ($`\hat{\beta_0}`$), and from there calculate the residual standard error ($`\hat{\sigma}`$). We do this in the order because the slope can be calculated directly from the data- in a simple regression it is just the covariance between *x* and *y* divided by the variance of *x*. 

Calculating the slope requires us to obtain the covariance of the variables *x* and *y* and then divide that by the variance of *x*. Technically, what we are seeing below is the numerator for the covariance and variance, so that is called the sum of squares. However, it is commonly known I believe to refer to sum of squares as a variance based on its function. 

**Step 1**: Calculating $`\hat{\beta_1}`$
```math
\hat{\beta_1} = \frac{\Sigma_{i=1}^n(x_i - \bar{x})(y_i - \bar{y})}{\Sigma_{i=1}^n (x_i - \bar{x})^2}
```

The intercept is the easiest calculation. We take the slope calculated from the previous step and subtract it from the mean of the outcome. 

**Step 2**: Calculating $`\hat{\beta_0}`$
```math
\hat{\beta_0} = \bar{y} - \hat{\beta_1\bar{x}}
```

The residual standard error is a bit tricky to calculate because it requires a lot of steps. Its name is also of a misnomer, it functions differently from the standard errors we are familiar with that are used for estimate hypothesis testing and it should be thought of as a standard deviation. So basically, this value represents the standard deviation of the residuals, which are the difference between the observed values and the predicted values. Therefore, we need to calculate just that. From the fixed effects above, we can calculate fitted values for each value of the predictor. Then each value is subtracted from the observed value, with a smaller difference indicating better model accuracy. Next they need to be squared to produce only positive residuals (removes negative signs) and summed together- this is known as the **residual sum of squares**. Next, it is divided by the number of observations minus 2 (for estimating two fixed effects), which transforms this value into a variance. Lastly, we take the square root to produce a standard deviation, which again we call the **residual standard error**. 

**Step 3**: Calculating $`\hat{\sigma}`$
```math
\hat{y_i} = \hat{\beta_0} + \hat{\beta_1}x_i
```
```math
\epsilon_i = y_i - \hat{y_i}
```
```math
\mathrm{RSS} = \Sigma_{i=1}^n \epsilon_i^2 
```
```math
\hat{\sigma} = \sqrt{\frac{RSS}{n-2}}
```

Now that we have our estimated residual standard error ($`\hat{\sigma}`$), we can use this value to calculate the standard errors for our fixed effects. This includes the y-intercept and other predictors in the model. For the y-intercept, the math that is onvovled is a bit tricky, but it is easier to follow for the predictor. After these standard errors are calculated, which will differ by fixed effect, then hypothesis testing can occur. 

**Step 4**: Calculating SE($`\hat{\beta_0}`$) and SE($`\hat{\beta_1}`$)

```math
SE(\hat{\beta_0}) = \sqrt{\hat{\sigma^2} \left( \frac{1}{n} + \frac{\bar{x^2}}{\Sigma(x_i -\bar{x})^2} \right)}
```
```math
SE(\hat{\beta_1}) = \sqrt{ \frac{\hat{\sigma^2}}{\Sigma(x_i - \bar{x})^2} }
```

Here we engage in hypothesis testing. Notice that the equation is the same for both fixed effects, which is to run a t-test by diving the beta estimate by its corresponding standard error. Afterwards the t-statistics can be converted into a p-value, which will then indicate of the beta estimate is significant or not. 

**Step 5** Hypothesis testing
```math
t = \frac{\hat{\beta}_j}{SE(\hat{\beta_j})}, \ \ j = 0,1
```
**Step 6**: Coefficient of determination ($`R^2`$)
```math
TSS = \Sigma_{i=1}^n (y_i - \bar{y})^2
```
```math
R^2 = 1 - \frac{RSS}{TSS}
```
#### Frequentist Approach (Simple Regression Using Matrix Algebra)
This approach is not as intuitive but it is highly recommended to learn since it is invaluable for calculating much more difficult models in the future, including multiple regression. This section involves a mixture of regular algebra and **matrix algebra**. First lets quickly cover what the rules are for matrix algebra.

**Rule 1 Matrix Addition/Subtraction**: Matrices must have the same dimensions to add or subtract their corresponding elements
- $`(A+B)_{ij} = A_{ij} + B_{ij}`$

**Rule 2 Scalar Multiplication**: Every element in a matrix gets multiplied by the scales
- $`(cA)_{ij} = c * A_{ij}`$

**Rule 3 Matrix Multiplication**: For matrices $`A`$ (m * n) and $`B`$ (n * p), the product $`AB`$ is an m * p matrix.
- $`\mathrm{Element}(AB)_{ij} = \Sigma_{k}A_{ij}B_{kj}`$
- Matrices must be **conformable**, meaning that the number of columns of $`A`$ must equal the number of rows of $`B`$.

**Rule 4 Transpose**: That transpose of matrix $`A`$ is denoted as $`A^T`$, which swaps the rows and columns. Column number 1 becomes row 1 and column number 2 becomes row 2 (etc.)

**Rule 5 Inverse**: This topic is tricky but basically and only for square matrices, we can **identify** the inverse of $`A`$, denoted as $`A^{-1}`$, because when this matrix is multiplied to $`A`$, it creates an **identity matrix** ($`I`$), meaning that this matrix has only 1's on the diagonal and 0's outside the diagonal.'

**Raw Sums of Squares ShortCut:** Multiplying the transpose of a matrix ($`A^T`$) by the matrix ($`A`$), will produce the raw (uncentered) sum of squares for that variable. 

With that out of the way, we can now go ahead and visualize what the end product of the simple regression will be. Notice I am saying the end product, this is not what we will start with. The goal here is to note that our data can be completely expressed as separate matrices and more importantly we can multiply matrices together to get values that we want. 

```math
\boldsymbol{\mathrm{Y}} = \begin{bmatrix} y_1 \\ y_2 \\ \vdots \\ y_n \end{bmatrix}, 
\quad \boldsymbol{\mathrm{X}} = \begin{bmatrix} 1 & x_1 \\ 1 & x_2 \\ \vdots & \vdots \\ 1 & x_n \end{bmatrix}, 
\quad \beta = \begin{bmatrix} \beta_0 \\ \beta_1 \end{bmatrix}, 
\quad \epsilon = \begin{bmatrix} \epsilon_1 \\ \epsilon_2 \\ \vdots \\ \epsilon_n \end{bmatrix}
```

The model for a linear regression expressed through matrix algebra looks like the equation below. Just like before, we need to calculate $`\hat{\beta_0}`$, $`\hat{\beta_1}`$, and $`\hat{\sigma}`$

```math
\boldsymbol{\mathrm{Y}} = \boldsymbol{\mathrm{X}}\beta + \epsilon
```
```math
\mathrm{Where} \epsilon \sim (0, \ \sigma^2I) 

```

**Step 1:** Calculating $`\beta_0`$ and $`\beta_1`$
```math
\hat{\beta} = (\boldsymbol{\mathrm{X}}^T\boldsymbol{\mathrm{X}})^{-1} \boldsymbol{\mathrm{X}}^T\boldsymbol{\mathrm{Y}}
```
```math
\mathrm{Where} \hat{\beta} = \begin{bmatrix} \hat{\beta_0} \\ \hat{\beta_1} \end{bmatrix}
```

**Step 2:** Calculating $`\hat{\sigma}`$
```math
\hat{\epsilon} = \boldsymbol{\mathrm{Y}} - \boldsymbol{\mathrm{x}}\hat{\beta}
```

To make sense of the next part- we need to understand variance and covariance algebra and matrices. A matrix is basically a table filled with numbers only, no characters, and then can potentially be any size. Our data can be expressed as a matrix, and needs to be to do the following calculations. First, we need to produce our **design matrix (X)**. Since we have two fixed effects and 100 data points (observations), this matrix will have two columns and 100 rows. The first column will contain information about the intercept, which means it will be a column where every value is equal to 1. The second column will contain the values of our predictor *x*. Next we will need to create the **transposed design matrix** ($`X^T`$). This matrix is exactly the same as the design matrix, instead now there are two rows and 100 columns- so visually we can think of the original matrix being rotated 45 degrees to the left (counter clockwise).

Here is where things get interesting, where we take the product of the transposed design matrix with its original version ($`X^TX`$)- also it **must be in this order**. Basically, the rule is the row number of the first matrix (2 rows) and the column number of the second matrix (2 columns) when multiplied will give us the dimensions of the produce matrix (2x2). So what exactly is going on here? There are basically 4 steps that are going one. Step 1: Every value of the first row for matrix 1 is **multiplied** to its corresponding value of the first column in matrix 2. Then all of those produces are summed into one value. Then this process repeats for row 1 matrix 1 with column 2 matrix 2, then row 2 matrix 1 with column 1 matrix 2, and lastly row 2 matrix 1 with column 2 matrix 2. Thus, producing a 2x2 matrix, which literally and mathematically represents a variance-covariance matrix, where it shows the sample size (*n*), the sum of the values of *x* (redundant, produced twice), and the variance of *x*. 

Here is an example of what that looks like:
```math
X^T X = \begin{bmatrix}
1 & 1 & \cdots & 1 \\
x_1 & x_2 & \cdots & x_n
\end{bmatrix}
\begin{bmatrix}
1 & x_1 \\
1 & x_2 \\
\vdots & \vdots \\
1 & x_n
\end{bmatrix}
= \begin{bmatrix}
\sum_{i=1}^n 1 & \sum_{i=1}^n x_i \\
\sum_{i=1}^n x_i & \sum_{i=1}^n x_i^2
\end{bmatrix}
= \begin{bmatrix}
n & \sum x_i \\
\sum x_i & \sum x_i^2
\end{bmatrix}
```

Now we need to understand what the $`^{-1}`$ aspect means in $`(X^TX)^{-1}`$. This is known as the **inverse**. It is a bit of mathematics I do not want to fully write out. The rule of thumb is that in a 2 x 2 matrix we are basically switching numbers across the diagonal and then dividing by a value called a **determinant**, which we will also not cover here. So anyway, we do this basically because its important and also this math here closely resembles the math used to calculate the intercept ($`\beta_0`$).

```math
(X^T X)^{-1} = \frac{1}{n \sum x_i^2 - (\sum x_i)^2} \begin{bmatrix}
\sum x_i^2 & -\sum x_i \\
-\sum x_i & n
\end{bmatrix}
```
Lastly, now that the inverse of the product has been calculated, we can multiply that by the **variance of the residual standard error**, to generate the **variance covariance matrix**. This 2 x2 matrix that we just calculated **quantifies the uncertainty** in the estimated coefficients ($`\hat{\beta_0}, \hat{\beta_1}`$)


**Step x**: Calculating $`\mathrm{Var}(\hat{\beta})`$
```math
\mathrm{Var}(\hat{\beta}) = \hat{\sigma}^2(X^TX)^{-1}
```

**Step 5**: Calculating standard errors
```
```



#### Bayesian Approach
The Bayesian approach treats estimates as **random variables with prior distributions**. This information then gets updated with data to produce **posterior distributions** using Bayes' Theorem (yea I don't get it): 
```math
p(\beta_0,\beta_1,\sigma|y,x) \ \alpha \ p(y|x,\beta_0,\beta_1,\sigma) * p(\beta_0, \beta_1,\sigma)
```
Likelihood from Guassian errors looks like this:
```math
p(y|x,\beta_0,\beta_1,\sigma) = \prod_{i=1}^n \frac{1}{\sqrt{2\pi\sigma^2}} \ exp \ \left( -\frac{(y_i - (\beta_0 + \beta_1x_i))^2}{2\sigma^2} \right)
``` 
Basically we state for our priors that $`\beta_0`$ and $`\beta_1`$ and normally distributed with a mean of 0 and a standard deviation of 10. We say that $`sigma`$ comes from an exponential of 1. 

Afterwards the posterior something occurs and **Markov Chain Monte Carlo (MCMC)** is used to sample from the posterior distribution. We then obtain the **posterior mean (or median)** and that is what is reposted as the estimate (point estimate) and 95% confidence intervals are produced in the same way.  

