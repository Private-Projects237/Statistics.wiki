# Overview
Here we will be taking a look at the math that underlies a two-way ANOVA. Additionally we will create a function that will be able to spit out step by step the calculation for each part. 

## Underlying Math Behind a Two-Way ANOVA
We are essentially taking the variance of the outcome and then identifying what proportion of the outcome is explained by the factors in the model vs what is not. To do this we need to calculate **five** types of sums of squares:
1. Total Sums of Squares
2. Sums of Squares for FactorA
3. Sums of Squares for FactorB
4. Sums of Squares for FactorA x FactorB
5. Residual (Error) Sums of Squares

### Total Sums of Squares
```math
SS_{Total} = \Sigma_{i=1}^a \Sigma_{j=1}^b \Sigma_{k=1}^{n_{ij}}(Y_{ijk}-\bar{Y}...)^2
```
### Sums of Squares for FactorA
```math

```
