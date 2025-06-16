# Overview
Here we will be describing the process for calculating means and standard deviations when they are not specifically mentioned in the manuscript.

## 1. Calculating means and standard deviations from confidence intervals (ex: 95 % CI)

**Confidence intervals** represent a range of values that represent with x% confidence what the population mean is. They are calculated by taking the mean of the sample, deciding what confidence level we want which translates to a z-score, multiplying that z-score by the standard error and then adding it and subtracting it from the sample mean. 

**Confidence levels**: There are different types of confidence levels, the most common is 95% which translates to a 1.96 z-score. Here is a table of confidence intervals that could be used and what their corresponding z-score is. 

| Confidence Level | Z-score |
|------------------|---------|
| 90%  | 1.645  |
| 95% | 1.96 |
| 99% | 2.575   |

**Standard error** indicates a value of precision for what our true population mean is. If the standard error is large, then that means there is less precision in our estimates. By itself the standard error is not the meaningful, but when multiplied by a z-score (from the table above) it can be used to create confidence intervals which are very meaningful. Additionally, the standard error is equal to the sample standard deviation divided by the square root of the sample size. So, if we have two of these three values, we can use them to calculate the other (ex: using standard error to calculate sample standard deviation). 

```math

SE_{x} = \frac{SD_{x}}{\sqrt{n_{x}}}

```

**calculating mean from CI**: Lowest CI is the smallest number from the range and Highest CI is the largest value from the 95% CI range. This formula works for any CI the paper reports. 

```math

Mean_{x} \ (95\% \ CI) = \frac{Lowest \ CI + Highest \ CI}{2}

```

**calculating standard error from CI**: You must know the z-score that corresponds with the CI chosen. Here is an example of finding the standard error from a 95% CI. The "2" is always present in the formula, no matter what z-score is chosen.  

```math

Standard \ Error_{x} \ (95\% \ CI) = \frac{Highest \ CI - Lowest \ CI}{2 \times 1.96}

```

**calculating the standard deviation from the standard error**: You must have calculated the standard error or else this formula won't work. You also need to know the sample size, what we are basically doing is changing the formula that calculates the standard error around to calculate the sample standard deviation. Confidence interval information is no longer needed in this step.

```math

SD_x  = SE_x \times \sqrt{n_{x}}

```

## Example:

| Table from Ponce et al., (2024)|
|--------------------------------|
| <img width="975" alt="Screenshot 2025-03-30 at 7 17 17 PM" src="https://github.com/user-attachments/assets/d71f3d82-caee-417a-b66b-67834ca28ac0" /> |


**Doing the math by hand (learning purposes)**: There are four confidence intervals highlighted above, each confidence interval can be used to calculate the sample mean and standard deviation. We will choose the Stoop test Congruent for Basal as an example (1.67 - 1.87). Since a 95% confidence interval was used, we will use the corresponding z-score 1.96 for calculating the standard error. The sample size in the paper was 43 males. We only care about the **mean** and **standard deviation**, the standard error is just an intermediate step.

```math
Mean_{x} \ (95\% \ CI) = \frac{1.67 + 1.87}{2} = 1.77
```
```math
Standard \ Error_{x} \ (95\% \ CI) = \frac{1.87 - 1.67}{2 \times 1.96} = 0.051
```
```math
SD_x  = 0.051 \times \sqrt{43} = 0.334
```

**Doing the math with R (recommended)**: I created a function that spits out the sample mean and standard deviation. It requires **four** inputs, the sample size (n), the lowest CI, the highest CI, and the z-score associated with the confidence level (ex: 1.96). Just copy and paste the function into R and then use the function with the same parameters as the paper.

*Sample Mean and SD from CI function*
```
generate_mean_sd_from_CI <- function(n, lowestCI, highestCI, z_score) {
  
  # 1. Calculate the sample mean
  mean = (lowestCI + highestCI)/2
  
  # 2. Calculate the standard error
  SE = (highestCI - lowestCI)/(2*z_score)
  
  # 3. Calculate the standard deviation
  SD = SE * sqrt(n)
  
  # Return the ouputs
  cat("The sample mean is:", mean,"\n")
  cat("The sample standard error is:", round(SE,3), "\n")
  cat("The sample standard deviation is:", round(SD,3), "\n")
}
```

*Using the function on the data from the example*
```
generate_mean_sd_from_CI(43, 1.67, 1.87, 1.96)
generate_mean_sd_from_CI(43, 1.53, 1.73, 1.96)
generate_mean_sd_from_CI(43, 1.09, 1.33, 1.96)
generate_mean_sd_from_CI(43, 1.02, 1.24, 1.96)
```

| Output from using the `generate_mean_sd_from_CI()` function on the example data|
|-------|
| <img width="463" alt="Screenshot 2025-04-01 at 2 23 27 PM" src="https://github.com/user-attachments/assets/8733d4e3-0f14-46fc-af18-95e2ddb835c7" /> |


## 2. Calculating standard deviations from standard errors of mean differences
This is not ideal but it potentially can save us some data. For a meta-analysis, we want to obtain the means, standard deviations, and sample sizes of conditions or timepoints. We really want this information so we can convert it into a pooled standard deviation and Cohen's d. Below is the formula for the pooled standard deviation, which is the denominator used in a mean difference to standardized the score.

```math

SD_{pooled} = \sqrt{ \frac{(n_{1} - 1)SD_{1}^2 - (n_{2} - 1)SD_{2}^2 }{n_1 + n_2 -2} }

```
However, there is one paper where essentially makes it impossible for us to calculate this denominator- so instead we will need to calculate almost like another version of the pooled standard deviation, and that is the mean difference standard deviation. This formula looks like this

```math 

SD_{diff} = \sqrt{SD_{1}^2 + SD_{2}^2 - 2 \times r \times SD_{1} \times SD_{2}}
```

So what is the problem? The first formula is what we want to calculate from the sample size and standard deviations of the reported data in the study. However, if a study instead reports **mean differences*** with their standard error- then we cannot use that information alone to calculate $`SD_{pooled}`$, instead we can use an approach to calculate `$`SD_{diff}`$`. Here is an example from a paper on how to do this.

| Example of Mean Differences in a Plot | Sample Sizes |
|---------------------------------------|--------------|
| <img width="661" alt="Screenshot 2025-06-16 at 3 04 25 PM" src="https://github.com/user-attachments/assets/ec13bf2b-7a2c-48b2-9612-2063d671be08" /> | <img width="1217" alt="Screenshot 2025-06-16 at 3 15 23 PM" src="https://github.com/user-attachments/assets/d7506f05-b03b-4501-9ff0-dcd9bf29b9fc" /> |

Okay so the plot above is showing mean differences and the standard error for the mean difference. What we will need to know is what the mean difference is, and then we will need to transform the standard error of the mean difference into the **standard deviation of the mean difference**. We do this by using the same equation as in the first section

```math 

SD_{diff} = SE_{diff} \times \sqrt{n}
```
Where
- $`n`$ = the smallest sample size !

Okay so below is a table showing how to calculate this information for the graph above. The 'mean difference' is the value of where the bar graph is at. The 'mean difference standard error' is the distance the error bar is from the 'mean difference' and it has to be a positive value!


| Category | Mean Difference Timepoints | Mean Difference Value | Standard Error Mean Difference | Smallest Sample Size Between Timepoints | Standard Error to Standard Deviation Equation | Standard Deviation Mean Difference |
|---|---|----|---|---|---|---|
| Category 1 | B02 - B01 | -20 | 8 | 3 | $`SD_{diff} = 8 \times \sqrt{3}`$ | 13.85 |
| Category 2 | B02 - B01 | 5 | 5 | 15 | $`SD_{diff} = 5 \times \sqrt{15}`$ | 19.36 |
| Category 3 | B02 - B01 | 27 | 18 | 2 | $`SD_{diff} = 18 \times \sqrt{2}`$ | 25.45 |

*Calculating Mean Difference Standard Deviation Function*
```
# mean_diff_se = the standard error for the mean difference
# Where n = the smallest sample size between time points for that category

generate_mean_diff_sd <- function(mean_diff_se, n) {
  
  # 1. Calculate the mean difference standard deviation
  mean_diff_sd = round(mean_diff_se * sqrt(n),2)

  # Return the ouputs
  cat("The mean difference standard deviation is:", mean_diff_sd,"\n")
}
```

*Using the function on the data from the example*
```
# Generate the values
generate_mean_diff_sd(8 , 3)
generate_mean_diff_sd(5 , 15)
generate_mean_diff_sd(18 , 2)
```

| Output from using the `generate_mean_diff_sd()` function on the example data|
|-------|
| <img width="378" alt="Screenshot 2025-06-16 at 3 29 26 PM" src="https://github.com/user-attachments/assets/f3c31bcf-a567-49a3-84d6-f2d03206f820" />|
 


