# Overview
This wikipage is going to be detailing the chapters from lme4: Mixed-effects modeling with R by Douglas M. Bates. The goal here is to have a more concise version of the book- mentioning and highlighting information that is most relevant and skipping over information that may not be exactly needed. The goal here is more on how to practically use these models and how to specify them correctly.

## Chapter 1: A Simple, Linear, Mixed-effects Model
- The difference between a fixed and random effect is more about the property of the levels of the categorical covariate than a property of the effects associated with them.
- Secondly, there is a distinction between "fixed-effects parameters", which are actual parameters that are estimated by the model and "random effects", which are technically not parameters. Another way is that if you added more data, if the levels increase then that is a characteristic of random variables (ex: increasing student number increases the level of student but not of sex). 
- Mixed models incorporate both fixed and random effects- any model with a random effects must always have a fixed effects component (aka the intercept). 