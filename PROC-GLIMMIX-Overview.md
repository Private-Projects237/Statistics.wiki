# Overview


## Concepts

- **Generalized Linear Models** allow for variables to follow other distributions besides normal (e.g., binomial, Poisson).
- They include random effects, which account for variability between groups or clusters.
- Correlation Structures: Correlations are modeled between observations *within* the same cluster/subject
- Link Functions: They can support various link functions (e.g., logit for binary data, log for count data).

## Example of Syntax

```
proc glimmix data=mydata;
   class group subject;
   model response(event='1') = predictor1 predictor2 / dist=binomial link=logit;
   random intercept / subject=subject;
run;
```

Where:
- `class`: specifies categorical variables
- `model`: defines the fixed effects and the distribution of the response variable (e.g., 'dist=binomial' for binary data with a logit link).
- `random`: specifies the random effects (e.g., random intercept for each subject)


## Why use `PROC GLIMMIX`?
- Data are not independent (e.g., repeated measures, nested data)
- Response variables have non-normal distributions.
- You need to model both fixed and random effects. 



