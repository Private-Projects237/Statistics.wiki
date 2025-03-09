


## Correlation Model

We have two response variables $`Y_1`$ and $`Y_2`$. These are **manifest variables** (observed) because they are contained in square boxes. In this model we are modeling the correlation between these two variables, which is denoted by lower case rho ($`\rho*`$). The asterisk (*) means that it is an **unknown** parameter that needs to be **estimated** (fig 1). 

Let's say that $`Y_1`$ and $`Y_2`$ are jointly distributed (are related to some degree). We can calculate the correlation with the following formula below. It is the covariance of $Y_1$ and $Y_2$ divided by the product of their standard deviations. The **covariance** can be broken down into the **expected value** of the product of scores of $`Y_1`$ minus the population mean (expected value) and the scores of $`Y_2`$ minus the population mean (expected value). 

```math

\rho = Corr(Y_1.Y_2) = \frac{Cov(Y_1,Y_2)}{\sqrt{Var(Y_1)Var(Y_2)}} = \frac{E[(Y_1 - E(Y_1))(Y_2-E(Y_2))]}{\sqrt{Var(Y_1)Var(Y_2)}}

```

There is one parameter to be estimated which is $`rho`$, the correlation coefficient, and the hypotheses that we would use for a correlation analysis are:

|Notation | Test Type |
|---------|-----------|
| $`H_0 : \rho = \rho_0 \ \text{vs} \ \ H_1 : \rho \neq p_0`$|Two-tailed |  
| $`H_0 : \rho \geq \rho_0 \ \text{vs} \ \ H_1 : \rho > p_0`$|Left-tailed  | 
| $`H_0 : \rho \leq \rho_0 \ \text{vs} \ \ H_1 : \rho < p_0`$|Right-tailed  |  

In many cases the hypothesized value is 0 itself, so we would go with the first hypothesis. We can also come up with confidence intervals for a correlation coefficient. 


| Path Diagram |
|----------------------------------|
| ![Screenshot 2025-03-08 at 5 32 30 PM](https://github.com/user-attachments/assets/079b6928-4528-465d-a85e-ce33fbb46d2f) |

## Univariate Simple Linear Regression Model

Consider a univariate (one variable-predictor) simple linear regression model involving a response variable Y and an explanatory variable X. 

Below is the path diagram for this model, both X and Y are manifest variables (squares). One-way arrow indicates a one-way predictive/regression type of relationship. So below we are saying x is predictive or impacts y. We also have an arrow term going from epsilon to Y, and lastly we have a one way arrow going from the digit 1 to Y, which allows us to include the intercept to the model. Notice that the regression coefficient there is $`\beta_0`$ and the coefficient from X to Y is $`\beta_1`$, which is the **slope coefficient** which is multiplied against X for the response variable Y. 


| Path Diagram |
|----------------------------------|
| ![Screenshot 2025-03-08 at 6 50 28 PM](https://github.com/user-attachments/assets/15d10913-2f8d-4c5f-9e7d-84c91563790e) | 

Here is the representation of this model as a statistical equation. We expect epsilon to be normally distributed and the mean to be 0. We denote the variance (which is unknown) as $`\sigma^2`$. 

```math
Y = \beta_{0}(1) + \beta_{1}X + \epsilon = \beta_{0} + \beta_{1}X + \epsilon

```
Where

```math
\epsilon \sim N(0,\sigma^2)
```

We can also express this models for individual subjects, so now we use subscripts for the resposne and explanatory variables. We will use the subscript $`i`$ to identify specific individuals. So now each individual has their own response variable, explanatory variable, and epsilon. $`i`$ is as large as there are subjects ($`n`$). The distribution of the error ($`\epsilon`$) remains the same as above.

```math
Y  = \beta_{0} + \beta_{1}X_{i1} + \epsilon_{i},

```
for $`i`$ = 1,2,...,$`n`$, where

```math
\epsilon_{i} \sim N(0,\sigma^2)
``` 

| Parameters to Estimate | Explanation  |
|------------------------|--------------|
| $`\beta_0`$    | the y-intercept |
| $`\beta_1`$    | the slope coefficient on X |
| $`\sigma^2`$   | the variance of the error term, $`\epsilon`$ |


## Univariate Multiple Linear Regression Model

Consider a univariate multiple regression model involving one response variable, $`Y`$, and three explanatory variables $`X_1`$, $`X_2`$, and $`X_3`$. 


Again the one-way arrow means there is a one way predictive/regression relationship. So our explanatory variables (manifest/observable), each one has an arrow going to our response variable (manifest/observable). So $`X_1`$ is allowed to impact $Y$, $`X_2`$ is allowed to impact $`Y`$, and $`X_3`$ is allowed to impact $`Y`$ in this model. We see that we have the 1 with a one way arrow going to the response variable, this allows us to include an intercept in the model (`$\beta_0$`), and we also have epsilon $`\e`$ with a one-way arrow starting at $`\epsilon`$ and ending at the response variable. Notice that $`Y`$ is not allowed to impact any of the other terms in this model. We also have **5 asterisk in this model**, one for each of the explanatory variable, one for the y-intercept, and another one for epsilon (this is for it's variance). So that tells us visually we have **5 parameters** that will need to be estimated.  

| Path Diagram |
|----------------------------------|
| ![Screenshot 2025-03-08 at 8 02 27 PM](https://github.com/user-attachments/assets/8c8647af-47a4-4bb5-a710-943ca2d043dd) |

Here is how the model looks like as a statistical equation:

```math
Y = \beta_0 + \beta_1X_1 + \beta_2X_2 + \beta_3X_3 + \epsilon
```
where

```math
\epsilon \sim N(0,\sigma^2)
```


The univariate regression model can also be expressed in **matrix form for individual units**. The way to interpret this is the vector bold **Y** (i think here it is scalar) is equal to a row vector called **X** times a column vector $`\beta`$, which is the 4 X 1 vector containing the beta **parameters*. The x vector contains 1 plus the explanatory variables in the model. Lastly **E** represents a 1x1 matrix containing the error term. This equation below is equivalent to the one above. 

```math 
\textbf{Y} = \textbf{X}\beta + \textbf{E}

``` 
Where:

![Screenshot 2025-03-08 at 7 21 46 PM](https://github.com/user-attachments/assets/888c07bf-45ce-4afa-ada5-01cbeab291aa)

Below is the data representation of all subjects in this model. So now we can see this as full vectors or matrixes, while the $\beta$ vector remains the same.

![Screenshot 2025-03-08 at 7 30 58 PM](https://github.com/user-attachments/assets/74f9c93e-c7f7-40b6-bdc5-48cde7c87150)

Here are the five parameters to estimate based on our path diagram

| Parameters to Estimate | Explanation  |
|------------------------|--------------|
| $`\beta_0`$    | the y-intercept |
| $`\beta_1`$    | the slope coefficient on $`X_1`$ |
| $`\beta_2`$    | the slope coefficient on $`X_2`$ |
| $`\beta_3`$    | the slope coefficient on $`X_3`$ |
| $`\sigma^2`$   | the variance of the error term, $`\epsilon`$ |


## Multivariate Multiple Linear Regression Model

Consider a multivariate multiple regression model involving two response variables, $`Y_2`$, and three explanatory variables $`X_1`$, $`X_2`$, and $`X_3`$. 


Here is a path diagram for this **multivariate multiple regression model**. We see here all the variables (explanatory and response variables) are all encased in squares, so they are all manifest or observable variables. Again, one-way arrows are a one-way predictive/regression type of relationship. We see one-way arrows coming out of our explanatory variables and they go to our response variables. We see that we have 1's that target the response variables respectively ($`beta_01`$ and $`beta_02`$), each having their own notation for the intercept. The same applies for the error terms, each response variable has one ($`epsilon_1`$ and $`\epsilon_2`$). There are no arrows emanating from $`Y_1`$ or $`Y_2`$, so that means they are not allowed to impact any other variables and they are not allowed to impact each other. Now, we also have this curve arrow going to $`\epsilon_1`$ and $`\epsilon_2`$, this means that the error terms are allowed to be correlate- the model is not forcing those two error terms to be uncorrelated. Finally, notice we have **11 asterisks** in this path diagram which means we have **11 parameters** we need to estimate in this model.

| Path Diagram |
|--------------|
| ![Screenshot 2025-03-08 at 7 34 21 PM](https://github.com/user-attachments/assets/47a2cc20-380c-4d81-b9c9-ff2c3d86d80e) |

Here is a representation of this model as a system of statistical equations- specifically two statistical equations. 

```math
Y_1  = \beta_{01} + \beta_{11}X_1 + \beta_{21}X_2 + \beta_{31}X_3 + \epsilon_1
```
```math
Y_2  = \beta_{02} + \beta_{12}X_1 + \beta_{22}X_2 + \beta_{32}X_3 + \epsilon_2
```
where:

```math
\epsilon_1 \sim N(0,\sigma_1^2), \epsilon_2 \sim N(0,\sigma_2^2) 
```

and $`Cov(\epsilon_1, \epsilon_2)`$ **may** be non-zero (that two way arrow connecting the error terms)

In addition, the explanatory variables $`X_1`$, $`X_2`$, $`X_3`$, are either (1) taken to be measured without error or (2) the analysis is done conditional on their observed values. We know this from the path diagram because we did not have arrows going from a X variable to another X variable.

Now this type of model can also be represented in matrix form in the following way. What makes this different from before is that now we have $`Y1`$ and $`Y2`$ in **Y**, we have another column for $\beta$, which contains the beta parameters for the regression equations and **E** contains the two error terms in that model. 

![Screenshot 2025-03-08 at 7 51 39 PM](https://github.com/user-attachments/assets/b4af9bc4-7978-4640-93c6-5e9b9a90bc0d)

Model notation again if we care about the what we are predicting for individual subjects, we use the $`i`$ subscript. This subscript is present for all terms in the model with the exception of the y-intercepts. Again the error terms are normally distributed and both can correlate with each other. Lastly the explanatory variables are taken to be measured without error or the analysis is done conditional on their observed variables. 

For the matrix representation for data for all the subjects looks like this. It has the same form as it did a couple slide ago but now **Y** contains the row response vectors of all subjects. We can see that the way we can get these error matrices is by stacking the row data vectors vertically.

![Screenshot 2025-03-08 at 7 55 41 PM](https://github.com/user-attachments/assets/655bacb5-bacf-425e-a460-543114a0567b)

Here are the **11 parameters** that need to be estimated.

| Parameters to Estimate | Explanation  |
|------------------------|--------------|
| $`\beta_{0j}`$    | the y-intercept in the equation for $`Y_j, j`$ = 1,2|
| $`\beta_{1j}`$    | the slope coefficient on $`X_1`$ in equation for $`Y_j, j`$ = 1,2 |
| $`\beta_{2j}`$    | the slope coefficient on $`X_2`$ in equation for $`Y_j, j`$ = 1,2 |
| $`\beta_{3j}`$    | the slope coefficient on $`X_3`$ in equation for $`Y_j, j`$ = 1,2 |
| $`\sigma_j^2`$   | the variance of the error term, $`\epsilon_j, j`$ = 1,2 |
| $`Cov(\epsilon_1,\epsilon_2)`$ |      |


## Exploratory Factor Analysis Model

Here is the path diagram for an example of an exploratory factor analysis model. We now have two ovals which represents **latent constructs or factors**, which are unobservable variables. In addition we have 5 squares containing variables Z1-5, which are manifest variables since they are squares. Now note that **all factors** are allowed to impact all of the manifest variables or **indicators**, because from each factors we have one-way arrows going to all 5 manifest variables. Now this is different from a **confirmatory factor analysis (CFA)** model where a given manifest variable is assumed to be an indicator for one factor. In the model here, each factor is allowed to impact each of the 5 manifest variables or indicators, so all 5 manifest variables are allowed to be indicators of both factors in this model (this is different from CFA). Notice there is no two-way arrows connecting the factors. This means the model assumes these factors are **not correlated** with each other- this is also different from CFA. 


| Path Diagram |
|--------------|
| ![Screenshot 2025-03-08 at 8 05 05 PM](https://github.com/user-attachments/assets/adefbd1c-50ee-4927-b203-c460eba267eb) |

Now this path diagram can be translated into a system of statistical equations. Here are the equations for this specific exploratory factor analysis model. This is weird because we are denoting the errors as eta- I am more familiar with them representing the effect of the factor, not F. 

```math 
Z_1 = \lambda_{11}F_1 + \lambda_{12}F_2 + \eta_1
```
```math
Z_2 = \lambda_{21}F_1 + \lambda_{22}F_2 + \eta_2
```
```math
Z_3 = \lambda_{31}F_1 + \lambda_{32}F_2 + \eta_3
```
```math
Z_4 = \lambda_{41}F_1 + \lambda_{42}F_2 + \eta_4
```
```math
Z_5 = \lambda_{51}F_1 + \lambda_{52}F_2 + \eta_5
```

In this type of statistical equation, the manifest variables are **standardized** response variables. The factors are unobservable latent construct and are called **common factors**. The lambdas are unknown constants called **factor loadings**, and final the eta's are unobservable random error terms and are called **specific factors**. Now this is very interesting, if we look back at the equations from above, the only things known are what is on the left of the equal sign, which are the observed Z variables. Everything on the right side of the equation needs to be estimated. 


Here are some additional assumptions that are indicated by the path diagram
- The error terms are assumed to be uncorrelated and the model will impose that assumption when it fits the model
- The covariance between Fi and etaj is going to equal to zero. This means the latent variable and the error terms are not correlated. 
- It also assumes that the covariance of the two common factors is that it is zero, that they are uncorrelated. This will also be imposed by the model. 

Now this system of equations is often represented as a matrix equation. The Z vector contains the standardized manifest variables, the lambda matrix contains the lambdas (factor loadings), F contains the two factors or latent construct and then **E** containing the error terms. So this is how someone could represent the path diagram using this matrix equation. 
 
![Screenshot 2025-03-08 at 8 24 27 PM](https://github.com/user-attachments/assets/0fd30b59-5773-466b-bd22-2d58317ab1d6)

From this system the following matrix equation can be obtained: 

```math
P_z = \Lambda\Lambda' + \Psi
```

Where **$`P_z`$** is the **correlation matrix** of the vector **Z** of standardized response variables, $`\Lambda`$ is the matrix of loadings, and $`\Psi`$ is the covariance matrix of the vector of error terms (specific factors), **E**, which is a diagonal matrix with the variances of the error terms on the signal. 

This matrix equation is called the system of **Factor Analysis Equations**. The initial factor analysis solution is obtained by solving this matrix equation for the loading matrix, $`\Lambda`$. 

Now this equation is very important for exploratory factor analysis. 

In this model there are **15 parameters** that need to be estimated.

| Parameters to Estimate | Explanation  |
|------------------------|--------------|
| $`\lambda_{i1}`$  | the loading manifest variable $`i`$ on Factor 1, $`i`$ = 1,...,5|
| $`\lambda_{i2}`$  | the loading manifest variable $`i`$ on Factor 2, $`i`$ = 1,...,5|
| $`\sigma_i^2`$ | the variance of the error term, $`\eta_i`$, $`i`$ = 1,...,5     |

Skipped a bunch of info after this


## Confirmatory Factor Analysis Model

In this model, the Z variables are indicators but there is no overlap. F1 is not allowed to impact $`Z_4`$ and $`Z_5`$, and F2 is not allowed to impact $`Z_1`$, $`Z_2`$, and $`Z_3`$. We have a two sided arrow between F1 and F2, so we are allow the factors to be correlated. Notice that each factor is allowed to impact only some indicators and no manifest variable is an indicator for more than one factor. This is more refined than then exploratory factor analysis we looked at. 
 
| Path Diagram |
|--------------|
| ![Screenshot 2025-03-08 at 8 38 45 PM](https://github.com/user-attachments/assets/91f2e1c2-3013-4673-bdb4-462f3e4e0d90) |

## Mediation models

Here we have a **partial mediation model**. Notice we have three response variables ($`Y_1`$, $`Y_2`$, $`Y_3`$). Each of them are a manifest variable, an observable variable. We have a number of one-way arrows, one going from $`Y_1`$ to $`Y_2`$, one from $`Y_2`$ to $`Y_3`$, and one from $`Y_1`$ to $`Y_3`$. We also have arrows coming from 1's, which are the intercepts and the error term as well ($`\epsilon`$).

| Path Diagram |
|--------------|
| <img width="854" alt="Screenshot 2025-03-08 at 10 10 28 PM" src="https://github.com/user-attachments/assets/73b213f3-79a6-4eef-9913-f0828fd70f92" />|

In this model:
- $`Y_1`$ is a predictor
- $`Y_3`$ is a response
- $`Y_2`$ is a mediator that affects the impact of the predictor $`Y_1`$ on the response of $`Y_3`$

So in this model, $`Y_1`$ impacts $`Y_3`$ directly, but it also impacts $`Y_3`$ indirectly through the mediator $`Y_2`$. 

Now here is a representation of this model as a system of statistical equations.

```math
Y_2 = \beta_{20} + \beta_{21}Y_1 + \epsilon_2
```
```math
Y_3 = \beta_{30} + \beta_{31}Y_1 + \beta_{32}Y_2 + \epsilon_3
```
Where:

```math
\epsilon_2 \sim N(0,\sigma_2^2), \epsilon_3 \sim N(0,\sigma_3^2),
```

and Cov($`\epsilon_2`$, $`\epsilon_3`$) may be non-zero

Now here is a model that is called a **complete mediation model**. In this model $`Y_1`$ impacts $`Y_3`$ only indirectly through $`Y_2`$. Because $`Y_1`$ can impact $`Y_3`$ indirectly through the mediator, it gives the name to the perfect mediation model or complete mediation model. 


```math
Y_2 = \beta_{20} + \beta_{21}Y_1 + \epsilon_2
```
```math
Y_3 = \beta_{30} + + \beta_{32}Y_2 + \epsilon_3
```
Where:

```math
\epsilon_2 \sim N(0,\sigma_2^2), \epsilon_3 \sim N(0,\sigma_3^2),
```

and Cov($`\epsilon_2`$, $`\epsilon_3`$) is not forced to be zero. 