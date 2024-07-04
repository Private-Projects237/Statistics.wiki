# Overview

To explain some concepts and code in R that are used for linear mixed effects model analysis for behavioral data.

## Disclaimer

The following document assumes that the assumptions for running a linear-mixed effects model have been met. 

## Packages

- The `lme4` package brings forth the `lmer()` function. This is the function that runs the linear mixed effects model.
- The `lmerTest` package provides p-values to the model created from using `lmer()`
- The `car` package allows you to use the `Anova()` function, which is a substitute to the `summary()` function that is used on the object that saves the model.
- The `emmeans` package allows you to use the `emmeans()` function which allows you to do pairwise comparisons.

```
library(lme4)
library(lmerTest)
library(car) 
library(emmeans)
```

## Example data

We will be using the GnG behavioral data for the Pilot Analysis as an example. For this dataset, what matters are four variables.
- ID: The ID of the participant
- Trial.Type: Whether the trial was a Go or a No-Go trial
- Day.Type: Which testing day it occurred on
- Power: The dependent variable that is a grand average of power between 300-600 milliseconds (ms)

The goal of this analysis is to:
- 1 Identify if there is a difference in brain activity between Go and No-Go trials
- 2 Identify if the ERP difference between Go and No-Go trials (if present) is different across the testing days.

To be more specific, we want to know if there is a P300 effect, which I think means that the average electrical activity amplitude between 300-600 ms in No-Go trials is different from the average electrical activity amplitude in the Go trial within that same time frame. Specifically, we need No-Go brain activity to be more positive than Go brain activity. This will establish an effect of the P300.

The other thing we need to consider is if this P300 effect is present **across all stress conditions** or if it is present in some, or if it is present in all but in some cases the difference (aka the P300 effect) is much larger in some days but not all.





