# Estimation and Hypothesis Testing

**Introduction to Statistical Inference · Homework 3**  
Parisa Mohammadi

[Questions](ISIFall2025Homework3.pdf) · [My solutions](HW3_Answer.pdf) · [Back to the course](../README.md)

---

*How do I choose between two estimates of the same quantity? And how much data do I need to detect a change?*

I started by estimating the parameters of a distribution and then used those ideas to study confidence intervals, hypothesis tests and statistical power.

## Comparing two estimators

In one problem, I compared the **method of moments** with **maximum likelihood** for a Gamma distribution. The method of moments uses sample summaries, such as the mean and variance, to solve for the parameters. Maximum likelihood looks for the parameter values that make the observed data most likely.

The simulation used 1,000 samples at each of five sample sizes, from 10 to 200 observations. Because the true shape and scale were known, I could ask two separate questions. Did an estimator consistently miss the true value in one direction? How much did its estimates vary across samples?

## What I Learned

- **Bias and variability.** I learned to compare estimators using mean squared error, which accounts for both the spread of the estimates and their bias.
- **Interval coverage.** I learned to check a confidence interval procedure by counting how often it captured the true parameter over repeated samples.
- **Power.** In a quality control problem, I tested whether a process mean had moved away from 10. Detecting a small shift required more observations than detecting a large one at the same power.
- **Likelihood ratio tests.** I learned how to compare the support the data give to two hypotheses and choose a rejection threshold that controls the probability of a false alarm.
