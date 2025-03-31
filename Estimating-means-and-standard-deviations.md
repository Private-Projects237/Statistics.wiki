# Overview
Here we will be describing the process for calculating means and standard deviations when they are not specifically mentioned in the manuscript.

# 1. Calculating means and standard deviations from confidence intervals (ex: 95 % CI)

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

**calculating mean from CI**: Lowest CI is the smallest number from the range and Highest CI is the largest value from the 95% CI range.

```math

Mean \ (95\% \ CI) = \frac{Lowest \ CI + Highest \ CI}{2}

```

**calculating standard error from CI**: You must know the z-score that corresponds with the CI chosen. Here is an example of finding the standard error from a 95% CI. The "2" is always present in the formula, no matter what z-score is chosen.  

```math

Standard \ Error \ (95\% \ CI) = \frac{Highest \ CI - Lowest \ CI}{2 \times 1.96}

```

**calculating the standard deviation from the standard error**: You must have calculated the standard error or else this formula won't work. You also need to know the sample size, what we are basically doing is changing the formula that calculates the standard error around to calculate the sample standard deviation. Confidence interval information is no longer needed in this step.

```math

SD_x  = SE \times \sqrt{n}

```

## Example:




