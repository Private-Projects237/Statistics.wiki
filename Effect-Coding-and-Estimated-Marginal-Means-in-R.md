# Overview

There has been some confusion about how to incorporate custom follow up tests on the output from emmeans. There are standard ways to do it, which come from built in functions that can be used within `emmeans()` or `contrast()`, however, there is uncertainty if these functions are doing what we expect them to be doing. The goal of this wiki page is to investigate different approaches to comparing the levels of a factor to a reference while trying to recreate those output using `emmeans()` and `contrast()`.

## Dummy Coding Simple Regression

