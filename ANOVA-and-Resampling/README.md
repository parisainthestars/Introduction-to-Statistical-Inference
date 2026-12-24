# ANOVA and Resampling

**Introduction to Statistical Inference · Homework 5**  
Parisa Mohammadi

[Questions](ISIHomework5.pdf) · [My solutions](ISIHomework5_Sol.pdf) · [Back to the course](../README.md)

---

*Does changing the pressure have the same effect on a material at every temperature?*

I used analysis of variance (ANOVA) to compare several groups and study how two factors work together. Other problems covered distribution checks, multiple testing, bootstrap confidence intervals and permutation tests.

## An example of interaction

In the composite material problem, I compared tensile strength at four temperatures and three pressures. The change from low to medium pressure was particularly useful for understanding *interaction*.

| Temperature | Mean strength at low pressure | Mean strength at medium pressure | Change |
|---|---:|---:|---:|
| Low | 182 MPa | 190 MPa | +8 MPa |
| Extreme | 166.5 MPa | 211 MPa | +44.5 MPa |

The same change in pressure had a much larger effect at the extreme temperature. A single average for the effect of pressure would hide that difference. This is what the **interaction term** in a two-way ANOVA helped me test.

## What I Learned

- **Distribution checks.** I used empirical distribution functions, Q–Q plots and the Kolmogorov–Smirnov test to compare a sample with a proposed distribution.
- **Multiple testing.** I learned the difference between controlling the chance of even one false positive and controlling the expected proportion of false positives among rejected hypotheses.
- **Resampling.** For the ball bearing problem, I resampled diameters with replacement to estimate uncertainty. For the battery life problem, I shuffled group labels to see how large a difference could arise under the null hypothesis.
