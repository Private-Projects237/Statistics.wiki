# Overview

Here we will be summarizing information from the [Weighted Effect Coding for Observational Data with wec](https://journal.r-project.org/archive/2017/RJ-2017-017/RJ-2017-017.pdf). This article which is on the R site was briefly discussed about in class and will be further explore here. The aim is to learn how to use effect coding in R, when to use it, and how does that change the interpretation of your results.

## Background

The article in which this wiki page gets its inspiration from compares the difference between three types of contrasts:
- Dummy coding
- Effect coding
- Weighted effect coding

### Dummy Coding

Dummy coding is the default approach used in R. It is the mean comparisons of levels in a factor to one level that is chosen as the reference. The mean of this reference will be represented as the y-intercept estimate. The beta estimates produced in the model will represent the effect or the difference between the reference and the level chosen to compare. The estimate of this effect can be added to the y-intercept estimate to produce the mean of that level for the outcome. Additionally, significance testing on the effect will determine if it is statistically significantly different from the reference or not, which will inform you if there is an effect or not. Thus, in a case where you have a regression model with one factor and k levels, the output of the model will produce the y-intercept estimate (the mean of the reference level/group) and the effect of the remaining levels in the factor compare to the reference. 

### Effect Coding

Effect coding is used when there is not a clear reference group/level in a factor. An example of this is salary income based on race. Instead of picking a specific race to function as the reference, the average income (sample mean), which is calculated by obtaining the means of the outcome by each level of a factor and then taking the mean of the means, will be that reference. Thus, when a regression model is produced, the output will represent a y-estimate that **does not** equal to the mean of a reference group, but instead a mean that represents the mean of the group means for the outcome. The beta estimates then indicate the effect or the difference between the mean of that level and the mean of the group means (all group means). Again, their significance or not inform whether they are significantly different from that mean of groups means or not. Notice that for this to work, one level of the factor will kinda need to be sacrificed- meaning their effect will not be calculable since their information will not be represented in the y-intercept nor in any of the betas!

### Weighted Effect Coding

Weighted effect coding builds upon the principle of effect coding but with one major difference. As mentioned above, effect coding is accomplished by comparing N-1 levels of a factor to the mean of the group/level means. A problem emerges when the number of observations for each group/level differ by a lot, also known as unequal sample sizes. In the paper cited above, this is the case when comparing the mean salary income of racial minorities to a grand mean (mean of means) of all races in the sample because whites make up a large portion of the sample. Thus, weighted effect coding takes this into account, by adjusting the grand mean to consider differences in the number of observations for each group/level of the factor.

## What does this look like in R? (Descriptives)

We can use the PUMS dataset to report the model differences by using dummy, effect, and weighted effect coding. 

```
library(wec)
library(psych)
data(PUMS)
```

We can then calculate the different types of means that can be used for the preferred contrasts. Again, there are three different types of means that can be used as a reference. For dummy coding, it can be the mean of one of the levels in the factor (white). For effect coding, it will represent the means of the group means, not considering differences in group sample sizes. Lastly, for weighted effect coding, the number of observations for each group are taken into account by essentially calculating the grand mean of the outcome as the reference. 

```
# Convert PUMS into a dataframe
PUMS <- data.frame(PUMS)

# Calculate the different means
group_means <- do.call(rbind, describeBy(PUMS$wage, PUMS$race))
white_ref = group_means$mean[4]
effect_ref = mean(group_means$mean)
weig_effect_ref = mean(PUMS$wage)
```

Below is the code that creates a visual about how the means of a factor can differ, how their group sample sizes can differ, and how the reference mean is changed depending on which contrast technique is used.

```
# Plot the mean wages by race while displaying sample size differences
PUMS %>%
  group_by(race) %>%
  summarise(Wages = mean(wage),
            n = n()) %>%
  mutate(Race = factor(race, 
                       levels = c("Hispanic", "White", "Black", "Asian"))) %>%
  ggplot(aes(x = Race, y = Wages, size = n)) +
  geom_point(color = "darkgrey") +  # Change point color to grey
  scale_size_continuous(range = c(25, 120)) +  # Adjust the size range (min, max)
  ylim(35000, 70000) +
  theme_classic() +
  labs(title = "Wages by Race Including Sample Size\n and Different Contrast Means") +
  theme(legend.position = "none",  # Remove the legend
        plot.title = element_text(hjust = 0.5, size = 16)) +  # Center the title and increase size
  geom_hline(yintercept = white_ref, linetype = "dashed", color = "blue", size = 1) +
  geom_hline(yintercept = effect_ref, linetype = "dashed", color = "black", size = 1) +
  geom_hline(yintercept = weig_effect_ref, color = "black", size = 1)

```

| Contrast Reference Mean By Dummy, Effect, and Weighted Effect | Article Image of Same Information|
|---------------------------------------|-----------------------|
| <img width="700" alt="Screenshot 2024-12-26 at 3 47 09 PM" src="https://github.com/user-attachments/assets/5fa41e4b-8fed-41df-acc6-af9d73b6cb3a" /> |   <img width="736" alt="Screenshot 2024-12-26 at 3 45 01 PM" src="https://github.com/user-attachments/assets/fe749406-6b8e-4945-a9c2-be71b2f87d3a" /> |

The recreated plot of the image in the article for the most part turned out the same. We can confirm the group sample sizes in the plots bu looking at a contingency table of race in the dataset. 

| Frequency of Races in the Dataset|
|----------------------------------|
|<img width="324" alt="Screenshot 2024-12-26 at 3 51 11 PM" src="https://github.com/user-attachments/assets/8f59296c-a8e8-467d-a15a-5cce200bfad1" />|

## Using Dummy Coding, Effect Coding, and Weighted Effect Coding in R


We can create different contrast coding by hand (it is a little bit off for weighted but close enough). The downside is that this is tedious and there is a chance of making errors when there are several levels. 

```
# Set Race as a factor
PUMS$Race <- factor(PUMS$race)

# Setting White as the reference (dummy coding)
white_ref <- cbind(c(1,0,0,0),
                   c(0,1,0,0),
                   c(0,0,1,0))

# Setting the mean of means as the reference (effect coding)
effect_ref <- cbind(c(1,0,0,-1),
                    c(0,1,0,-1),
                    c(0,0,1,-1))

# Setting the grand mean as the reference (weighted effect coding)
his_white <- PUMS$race[PUMS$race %in% c("Hispanic", "White")]
blk_white <- PUMS$race[PUMS$race %in% c("Black", "White")]
asi_white <- PUMS$race[PUMS$race %in% c("Asian", "White")]
prop.table(table(his_white))
prop.table(table(blk_white))
prop.table(table(asi_white))

weig_effect_ref <- cbind(c(1,0,0,-.11),
                    c(0,1,0,-.10),
                    c(0,0,1,-.065))
```

| Dummy coding by hand | Effect coding by hand | Weighted effect coding by hand|
|----------------------|-----------------------|-------------------------------|
| ![Screenshot 2024-12-26 at 4 31 49 PM](https://github.com/user-attachments/assets/4b73a4c6-0870-43b8-b5c1-6b18534a8679) | ![Screenshot 2024-12-26 at 4 32 12 PM](https://github.com/user-attachments/assets/d531e80b-bfa2-4b5f-b4d5-6cabc1ac6a2d)| ![Screenshot 2024-12-26 at 4 32 38 PM](https://github.com/user-attachments/assets/5de17fd6-faf3-4aab-ad8a-f415cd29d902) |

Another approach is to use functions to create the desired contrast codes
- `contr.treatment()` for dummy coding
- `contr.sum` for effect coding
- `contr.wec` for weighted effect coding

```
# Creating contrasts using code
contrasts(PUMS$race.effect) <- contr.treatment(4, base = 4)
contrasts(PUMS$race.effect) <- contr.sum(4)
contrasts(PUMS$race.effect) <- contr.wec(PUMS$race.effect,"White")
```
These `cntr.` functions are creating matrices, in which are then implemented as contrasts in the data to do the mean comparisons we want. For dummy and effect coding, the first parameter indicates the size of the matrix- thus it will be equal to the number of levels in the factor. The second parameter for `contr.treatment` will set which row as the reference (all of the values in the row will be 0). For effect coding, it seems the last row will always be the reference, so we will likely need to create code to then move that row somewhere else if needed. Lastly for `contr.wec`, the first parameter is the factor variable and the second parameter is the level that will be 'sacrificed' in a way.

| Dummy coding by code | Effect coding by code | Weighted effect coding by code|
|----------------------|-----------------------|-------------------------------|
|![Screenshot 2024-12-26 at 5 09 00 PM](https://github.com/user-attachments/assets/b0656364-e3d5-44c9-a4b9-070669488547) | ![Screenshot 2024-12-26 at 5 09 27 PM](https://github.com/user-attachments/assets/75a9de32-d60d-416b-ac13-9de499a47a96) | ![Screenshot 2024-12-26 at 5 09 52 PM](https://github.com/user-attachments/assets/3ceaa307-1b45-4a71-883e-9a99dc2208fc) |
