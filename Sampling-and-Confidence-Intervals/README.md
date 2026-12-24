# Sampling and Confidence Intervals

**Introduction to Statistical Inference · Homework 2**  
Parisa Mohammadi

[Questions](ISIFall2025Homework2.pdf) · [My solutions](ISI_HW2_Solutions.pdf) · [Back to the course](../README.md)

---

*What changes when I take a larger sample, and what changes when I repeat the same experiment many times?*

I worked on problems about election polls, household income surveys and repeated games of roulette. In each case, I had to decide what I was averaging and how much that average could vary from one sample to the next.

## One sample or many samples?

One question asked me to compare two histograms of exam scores. The first uses the scores of **50 students**. For the second, I take 1,000 samples of 50 students each and record the mean of every sample.

The first histogram shows how much individual scores vary. The second shows how much the *sample mean* varies. For independent observations with a common standard deviation, the standard error of the mean is

$$
\mathrm{SE}(\bar X)=\frac{\sigma}{\sqrt n}.
$$

That square root explains a result I used in the survey problems. At the same confidence level and variability, cutting the margin of error in half requires **four times as many observations**.

## What I Learned

- **Large samples.** The law of large numbers tells me where the average settles. The central limit theorem helps me describe the fluctuations around that value.
- **Survey design.** In the household income problem, I compared random sampling across the whole city with sampling separately within districts. The precision depended on how much incomes varied within each district and how I divided the sample among them.
- **Confidence intervals.** I learned when to use a t interval for a mean and why estimating the population standard deviation matters more in small samples.
