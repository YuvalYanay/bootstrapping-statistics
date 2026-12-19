# Bootstrap Hypothesis Testing: Do Smoking Fathers Smoke Less During Pregnancy?

A small statistics project that uses **bootstrapping** with **NumPy** to test whether smoking fathers significantly reduce their cigarette consumption after their partner becomes pregnant. The whole bootstrap is fully vectorized, with no Python `for` loops.

## Background

Smoking during pregnancy is known to harm the fetus, and this risk applies not only to smoking mothers but also to smoking fathers, through second-hand smoke. It is therefore advisable for expecting fathers to quit or reduce smoking.

**Research question:** Did smoking fathers significantly reduce their cigarette consumption after their partner became pregnant?

## Data

The number of cigarettes per day was recorded for 8 fathers, before and after the pregnancy (paired samples):

| Father | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|
| Before | 10 | 30 | 20 | 4 | 12 | 25 | 20 | 12 |
| After | 2 | 15 | 20 | 3 | 10 | 10 | 0 | 15 |
| Difference (before − after) | 8 | 15 | 0 | 1 | 2 | 15 | 20 | −3 |

A positive difference means the father reduced smoking. The mean difference is **7.25 cigarettes per day**.

## Method

Since the sample is very small (n = 8) and we cannot assume the data is normally distributed, we used **bootstrapping** instead of a classic t-test.

**Hypotheses:**

- **H0:** μ_before − μ_after ≤ 0 (no reduction)
- **H1:** μ_before − μ_after > 0 (fathers reduced smoking)
- Significance level: **α = 0.05**

**Steps:**

1. Compute the paired differences and their mean.
2. Draw **B = 10,000** bootstrap resamples of the differences (with replacement) in a single NumPy call, using a `(100, 100, 8)` array.
3. Compute the mean of each resample along `axis=2`.
4. Compute a **95% confidence interval** in two ways:
   - **Classic:** mean ± 2 × (standard deviation of the bootstrap means)
   - **Percentile:** the 2.5th and 97.5th percentiles of the bootstrap means
5. Compute a one-sided **p-value**: shift the bootstrap means so they are centered at 0 (simulating H0), then take the proportion of shifted means that are ≥ the observed mean difference.
6. Plot a histogram of the bootstrap means with the percentile bounds.

## Results

| Measure | Value |
|---|---|
| Mean difference | 7.25 cigarettes/day |
| Standard deviation of bootstrap means | ≈ 2.84 |
| 95% CI (classic) | ≈ [1.58, 12.92] |
| 95% CI (percentile) | ≈ [1.88, 12.88] |
| p-value | ≈ 0.006 |

*Exact values change slightly between runs because the resampling is random.*

## Conclusion

Both confidence intervals lie entirely above 0, and the p-value is well below α = 0.05. Therefore, we **reject the null hypothesis**: smoking fathers significantly reduced their cigarette consumption after their partner became pregnant, by about 7 cigarettes per day on average.

**Limitation:** The sample includes only 8 fathers, so the result should be confirmed with a larger sample.

## Time Complexity

Both a loop-based bootstrap and the vectorized NumPy version are **O(n · B)**, where *n* is the sample size and *B* is the number of bootstrap iterations. The NumPy version is much faster in practice because its loops run in compiled C with a single Python call, while a Python `for` loop pays interpreter overhead on every iteration.

## How to Run

**Requirements:** Python 3, NumPy, Matplotlib, Jupyter.

```bash
pip install numpy matplotlib jupyter
jupyter notebook bootstrap_project.ipynb
```

Run all cells from top to bottom. To get identical results on every run, add `np.random.seed(0)` before the resampling cell.

## Project Structure

```
.
├── bootstrap_project.ipynb   # The full analysis
└── README.md                 # This file
```

## Skills Practiced

- Vectorized resampling with multi-dimensional NumPy arrays
- Aggregation along an `axis`
- Boolean masks for computing proportions
- `np.percentile`, `np.std`, `flatten`
- Bootstrap confidence intervals and hypothesis testing
- Plotting with Matplotlib

## Source

The data and problem are based on the course *Applied Statistical Learning*, lecture "Hypothesis Testing with Bootstrapping – Paired Samples" (Dr. Zohar Barnett-Itzhaki).
