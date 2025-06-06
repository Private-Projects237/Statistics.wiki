# Overview
This wikipage will describe the process of running a meta analysis on example data from the 'meta' package. We will discuss the math that is taking place, create our own functions to calculate outputs, and then compare those outputs to professionally design functions to run meta analyses. 

## Fleiss199cont
```
# Loack in packages
library(meta)

# Load in the data
data(Fleiss1993cont)
Fleiss1993cont
```
|Fleiss1993cont data|
|-------------------|
| ![Screenshot 2025-06-05 at 7 46 51 PM](https://github.com/user-attachments/assets/86765201-2501-4550-8cd4-bbb76d26c2ee) |

Above we have the Fleiss1993cont data. This dataset contains 5 rows, which represents results from 5 studies. There are 8 variables in this dataset which mean the following:
- `study`: The name of the author for that study
- `year`": The year the study came out
- `n.psych`: The sample size of the psychotherapy group 
- `mean.psyc`: The estimated mean in the psychotherapy group
- `sd.psych`: The standard deviation of the psychotherapy group
- `n.cont`: The sample size of the control group
- `mean.cont`: The estimated mean in the control group
- `sd.cont`: The standard deviation in the control group 

The purpose of this study was to investigate how psycho therapy treatment influence medical utilization (e.g., days of hospital stay). 

A shortcut we can do to essentially run most of the meta-analysis from this data is to use the `metacont()` function from the 'meta' package. This function is pretty comprehensive, taking in several inputs, the main ones being the means, standard deviations, and sample sizes of two groups, but that really is just scratching the surface.

Below we will use this function on our data and then report the output plus the plot. We will also set the `method.smd= "Hedges"`, but keep in mind this is the default setting. 
```
# Calculate and pool SMDs
meta <- metacont(n.e = n.psyc, mean.e = mean.psyc, sd.e = sd.psyc, 
                 n.c = n.cont, mean.c = mean.cont, sd.c = sd.cont, 
                 data = Fleiss1993cont, sm = "SMD", studlab = study, method.smd = "Hedges")
# Print out the summary
summary(meta)
# Print out a forest plot
forest(meta)
```

| `summary(meta)` |
|-----------------|
| ![Screenshot 2025-06-05 at 8 47 27 PM](https://github.com/user-attachments/assets/c5bb3818-af09-4300-a754-35074d177c0c) |




