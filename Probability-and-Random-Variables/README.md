# Probability and Random Variables

**Introduction to Statistical Inference · Homework 1**  
Parisa Mohammadi

[Questions](ISIFall2025Homework1.pdf) · [My solutions](ISI_HW1_Solutions.pdf) · [Back to the course](../README.md)

---

*If a witness is very good at recognizing blue taxis, how likely is it that the taxi they saw was actually blue?*

The first homework starts with variance, covariance and distribution functions. I then used conditional probability and expectation to solve problems about prediction, device lifetimes and signals.

## The blue taxi problem

Only one of the 100 taxis in the city is blue. The witness correctly identifies a blue taxi 99% of the time and calls a green taxi blue 2% of the time.

I found it easier to think about **10,000 sightings**. If each taxi is equally likely to appear, I would expect 100 sightings of the blue taxi and 9,900 of green taxis. The witness would correctly report blue about 99 times and incorrectly report blue about 198 times.

So among all the reports of a blue taxi, only **one in three** would be correct. The large number of green taxis makes even a small error rate matter.

## What I Learned

- **Conditional probability.** I learned to write down what I already know before choosing which probability to calculate. In the taxi problem, the starting point is the witness’s report.
- **Prediction.** When the loss is squared error, the best prediction is the conditional mean. I used this idea to predict one coordinate of a point when I knew the other.
- **Signal quantization.** I used the same idea to choose a single value to represent a whole interval of signal amplitudes. The best value depends on how the amplitudes are distributed inside that interval.
