# Overview
Here we will be exploring the higher order factor model using the sample data from HolzingerSwineford1939.

## Generate the data
```

corr_matrix <- matrix(c(
  1.000, 0.297, 0.441, 0.373, 0.293, 0.357, 0.067, 0.224, 0.390,
  0.297, 1.000, 0.340, 0.153, 0.139, 0.193, -0.076, 0.092, 0.206,
  0.441, 0.340, 1.000, 0.159, 0.077, 0.198, 0.072, 0.186, 0.329,
  0.373, 0.153, 0.159, 1.000, 0.733, 0.704, 0.174, 0.107, 0.208,
  0.293, 0.139, 0.077, 0.733, 1.000, 0.720, 0.102, 0.139, 0.227,
  0.357, 0.193, 0.198, 0.704, 0.720, 1.000, 0.121, 0.150, 0.214,
  0.067, -0.076, 0.072, 0.174, 0.102, 0.121, 1.000, 0.487, 0.341,
  0.224, 0.092, 0.186, 0.107, 0.139, 0.150, 0.487, 1.000, 0.449,
  0.390, 0.206, 0.329, 0.208, 0.227, 0.214, 0.341, 0.449, 1.000
), nrow=9, ncol=9, byrow=TRUE)

# Set row and column names
rownames(corr_matrix) <- c("y1", "y2", "y3", "y4", "y5", "y6", "y7", "y8", "y9")
colnames(corr_matrix) <- c("y1", "y2", "y3", "y4", "y5", "y6", "y7", "y8", "y9")
```
## Specify the model
*without labels*
```
# Specify the model
mod <- '
  # measurement model (fixed = 3; free = 6)
  F1 =~ 1*y1 + y2 + y3
  F2 =~ 1*y4 + y5 + y6
  F3 =~ 1*y7 + y8 + y9
  
  # structural model (fixed = 0; free = 3)
  H =~ NA*F1 + F2 + F3
  
  # first order factor residual variances (fixed = 0; free = 3)
  F1 ~~ F1
  F2 ~~ F2
  F3 ~~ F3
  
  # second order factor variance (fixed=1; free=0)
  H ~~ 1*H
  
  # residual variance of indicators (fixed = 0; free = 9)
  y1 ~~ y1
  y2 ~~ y2
  y3 ~~ y3
  y4 ~~ y4
  y5 ~~ y5
  y6 ~~ y6
  y7 ~~ y7
  y8 ~~ y8
  y9 ~~ y9
  
  # Total estimated parameters = 9*10/2 = 45
  # Fixed parameters = 3 + 1 = 4
  # Freely estimated parameters = 6 + 3 + 3 + 9  = 21
  # df = 45 - 21 = 24
'
```
*with labels*
```
mod <- '
  # measurement model (fixed = 3; free = 6)
  F1 =~ paste(1)*1*y1 + a*y2 + b*y3
  F2 =~ paste(1)*1*y4 + c*y5 + d*y6
  F3 =~ paste(1)*1*y7 + e*y8 + f*y9
  
  # structural model (fixed = 0; free = 3)
  H =~ j*NA*F1 + k*F2 + l*F3
  
  # first order factor residual variances (fixed = 0; free = 3)
  F1 ~~ g*F1
  F2 ~~ h*F2
  F3 ~~ i*F3
  
  # second order factor variance (fixed = 1; free = 0)
  H ~~ paste(1)*1*H
  
  # residual variance of indicators (fixed = 0; free = 9)
  y1 ~~ m*y1
  y2 ~~ n*y2
  y3 ~~ o*y3
  y4 ~~ p*y4
  y5 ~~ q*y5
  y6 ~~ r*y6
  y7 ~~ s*y7
  y8 ~~ t*y8
  y9 ~~ u*y9
'
```

## Run the CFA
```
# Create a CFA model
fit <- cfa(mod, sample.cov = corr_matrix, std.lv = FALSE, sample.nobs = 301)

# Obtain model outpur
summary(fit, fit.measures = TRUE, rsquare = TRUE)
parameterEstimates(fit)
standardizedSolution(fit)
``` 

# Model Specification

## 1. Show the path diagram
*without labels*
```
# Path diagram
library(semPlot)
p <- semPaths(fit, whatLabels = "std",
              sizeMan = 5,
              nCharNodes = 0, nCharEdges = 0,
              edge.width = 1.5, node.width = 1.4,
              rotation = 4,
              edge.color = "black",
              edge.label.cex = 1,
              style = "ram",
              mar = c(2, 4, 2, 4)) # D L U R
```
*with labels*
```
# Path diagram
library(semPlot)
p <- semPaths(fit, whatLabels = "name",
              sizeMan = 5,
              nCharNodes = 0, nCharEdges = 0,
              edge.width = 1.5, node.width = 1.4,
              rotation = 4,
              edge.color = "black",
              edge.label.cex = 1,
              style = "ram",
              mar = c(2, 4, 2, 4)) # D L U R
```
| Path Diagram of the Higher Order Model (without labels) | Path Diagram of the Higher Order Model (with labels) |
|---------------------------------------------------------|------------------------------------------------------|
| ![Screenshot 2025-04-24 at 9 34 08 PM](https://github.com/user-attachments/assets/9fc15510-ec57-4c20-a9b7-0cfbfd8285ff) | ![Screenshot 2025-04-24 at 9 47 03 PM](https://github.com/user-attachments/assets/bedd426d-daa9-42bd-ad06-24c692cc8723) |

## 2. Equations and Matrices
