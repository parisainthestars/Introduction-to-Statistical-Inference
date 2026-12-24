# Comparing Groups and Distributions

**Introduction to Statistical Inference · Homework 4**  
Parisa Mohammadi

[Questions](ISIFall2025HW4.pdf) · [My solutions](HW4_Sol.pdf) · [Back to the course](../README.md)

---

*When two columns of measurements appear side by side, should I treat them as independent samples or as pairs?*

This homework covered comparisons of means, proportions and variances. It also included questions about category counts and how well a proposed distribution fits the data.

## Why pairing matters

In one problem, the same **15 patients** had their glucose levels measured before and 48 hours after a treatment. Each patient contributed a pair of observations.

I worked with the difference between the two log measurements for each person. This gave me 15 changes to analyze. A patient who started with a high value could still have a small change, which would be easy to miss if I looked only at the two group averages.

The logarithm also changed how I interpreted the result. A difference on the log scale corresponds to a *ratio* on the original scale.

## What I Learned

- **Comparing means.** I learned to check whether the observations were paired first. For independent groups, I then considered whether it made sense to assume equal variances.
- **Proportions and counts.** I used tests for proportions to compare event rates and Pearson’s chi-square statistic to compare observed counts with the counts expected under a model.
- **Checking assumptions.** The questions on variance, Weibull fitting and rank-based methods made me think about which assumptions each test needs and what its result actually tells me.
