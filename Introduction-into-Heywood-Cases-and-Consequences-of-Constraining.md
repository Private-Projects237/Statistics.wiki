# Overview
This page will be discussing concepts of constraining in CFA and Heywood cases. The purpose is to build a better understanding of how model fit is influenced by Heywood cases, constraining, and constraining due to Heywood cases. The goal is to use this knowledge to aid with scale development studies. To keep this Github wiki at a reasonable length, most of the code will not be provided, instead just the output to get the point across.

[AFTER SPEAKING WITH DR. FRANCIS A HEYWOOD CASE IS WHEN THERE IS A NEGATIVE NUMBER FOR THE VARIANCE OF A FACTOR - IT IS NOT THE SAME AS A FACTOR LOADING BEING GREATER THAN 1. HE ALSO DOES NOT AGREE WITH FIXING HEYWOOD CASES AKA VARIANCES TO 0, JUST CALL IT A BAD MODEL AND MOVE ON]

## Testing the Effect of a 0 Constraint on a 1 Factor Model
A dataset was created with 5 variables and a 5-point Likert response for each variable. There are 500 observations. The dataset was created from a vector that contained values from a normal distribution (mean = 0, sd = 1) that was then multiplied by the same factor loading (.8) five times (to create 5 variables) plus some error at random. This generated 5 continuous variables that correlated strongly with the latent factor and moderately with each other. We then converted these numeric values into integers (1,2,3,4,5) that we can use categorically and correlate using a polychoric correlation. 

| Correlations Between Latent Factor and Variables | Viewing the data as Categorical | Polychoric Correlations Between Items |
|--------------------------------------------------|---------------------------------|---------------------------------------|
| <img width="474" alt="Screenshot 2025-06-13 at 12 06 18 PM" src="https://github.com/user-attachments/assets/060e2a1a-a1f7-4b3e-9950-4a8ecf5e2f05" /> | <img width="213" alt="Screenshot 2025-06-13 at 12 07 13 PM" src="https://github.com/user-attachments/assets/6f6e3545-9f0e-4b0f-9adf-68453cb60abd" /> | <img width="274" alt="Screenshot 2025-06-13 at 12 09 55 PM" src="https://github.com/user-attachments/assets/6fa02736-9a4b-4144-b795-7d9981898c45" /> |


7 model were specified below to investigate what the consequences are for:
- a) constraining an items factor loading to 0, and 
- b) not specifying an item in the model. 
```
mod0 <- '
  # Latent factor
  F1 =~ 1*item1 + item2 + item3 + item4 + item5
'
mod1 <- '
  # Latent factor
  F1 =~ 1*item1 + item2 + item3 + item4 + 0*item5
'
mod1.1 <- '
  # Latent factor
  F1 =~ 1*item1 + item2 + item3 + item4 
'
mod2 <- '
  # Latent factor
  F1 =~ 1*item1 + item2 + item3 + 0*item4 + 0*item5
'
mod2.1 <- '
  # Latent factor
  F1 =~ 1*item1 + item2 + item3 
'
mod3 <- '
  # Latent factor
  F1 =~ 1*item1 + item2 + 0*item3 + 0*item4 + 0*item5
'
mod3.1 <- '
  # Latent factor
  F1 =~ 1*item1 + item2 
'
```

There are some interesting results below to learn from. The first is about model specification. There is a huge difference between constraining an item to 0 and not including it in the model. In the former, the item stays in the model and its factor loading is forced to be 0. However, when this item is not included in the model, it is not given a factor loading at all- therefore it is as if the dataset does not have the item to begin with. `mod1.1` was used in a secondary subset dataset, where 'item5' was removed, and it produced the exact same factor loadings and model fit indices (fit1.1 vs fir1.1.1) as `mod1.1` from the full 5 item dataset. 

Thus, from this conclusion, when comparing CFA model outputs, they must have the same items included into the model, they cannot simply just not specify an item into the model, because in some cases that is equivalent to throwing out that variable from the dataset, which is bad. Therefore the alternative approach should be to constrain the factor loadings of items, so that model comparison can still be appropriate.

The other takeaway is the effect from constraining items to 0. We see that this massively produces worse model fit indices, and the difference is drastic. So what is going on here? The idea is that we are trying specify a model that will reproduce as best as possible the **observed sample variance-covariance matrix** from the model. So from the four models that were created from the same dataset, their sample variance-covariance matrix are identical. However, we see that their produced or 'fitted' variance-covariance matrix, what the model is predicting, varies across the models, which makes sense, and here is where it becomes obvious why constraining factor loadings to 0 produces awful model fit. The fitted variance-covariance matrices are essentially forcing correlations between the item that was forced to have a factor loading of 0 and other items to be 0! Thus, creating a matrix that varies greatly from the observed one! Additionally, we can see this clearer in the **residual covariance matrix**
 
| Model Fit Comparison | Factor Loadings of mod1 | 
|----------------------|-------------------------|
| <img width="458" alt="Screenshot 2025-06-13 at 12 35 19 PM" src="https://github.com/user-attachments/assets/cb2fe6c8-825c-4691-ad55-5d1eae2322b8" /> | <img width="406" alt="Screenshot 2025-06-13 at 12 24 35 PM" src="https://github.com/user-attachments/assets/96e0385c-2817-4811-af3a-d921da5cd3a7" /> | 

| Factor Loadings of mod1.1 | Factor Loadings of mod1.1 in subset data |
|---------------------------|------------------------------------------|
| <img width="406" alt="Screenshot 2025-06-13 at 12 24 53 PM" src="https://github.com/user-attachments/assets/1d9bc723-b14a-4ee0-b0d0-bbcc7ea7e6d8" /> | <img width="406" alt="Screenshot 2025-06-13 at 12 32 59 PM" src="https://github.com/user-attachments/assets/6a25ebca-14da-4625-b6a5-fe4ca4a0cf61" /> |


| Observed Sample Variance-Covariance Matrix | Model Implied Variance-Covariance Matrix | Residual Variance Covariance Matrix |
|--------------------------------------------|------------------------------------------|-------------------------------------|
| <img width="333" alt="Screenshot 2025-06-13 at 1 05 16 PM" src="https://github.com/user-attachments/assets/e63f5e00-13e7-4d30-899a-e337381612c7" /> | <img width="333" alt="Screenshot 2025-06-13 at 1 07 06 PM" src="https://github.com/user-attachments/assets/9e570d1f-ec73-41a0-a77e-b5906a4a07e1" /> | <img width="333" alt="Screenshot 2025-06-13 at 1 10 51 PM" src="https://github.com/user-attachments/assets/2f6b0ea6-ac7f-480e-9590-572902ad16dd" /> |








