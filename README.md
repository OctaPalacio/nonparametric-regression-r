# Nonparametric regression in R: kernel and local linear smoothers

Final project for **Introduction to Statistics and Data Science** at the University of Buenos Aires (first semester 2024), by Juli Garbulsky, Octavio Palacio and Luz Del Valle Rodriguez.

The project studies the relation between hip circumference and thigh length (buttock–knee length) in girls and young women. It uses the 1977 US anthropometric survey of children ([AnthroKids, NIST](https://math.nist.gov/~SRessler/anthrokids/)), with 3,900 individuals up to 20 years old.

## Contents

**Theory.** For the Nadaraya–Watson estimator we prove that

- the fitted values are a linear transformation of the responses, Ŷ = S Y, and we give S explicitly;
- the leave-one-out estimate can be computed without refitting, m̂⁻ⁱ(Xᵢ) = (m̂(Xᵢ) − Yᵢ wᵢ(Xᵢ)) / (1 − wᵢ(Xᵢ)), so cross-validation reduces to CV(h) = (1/n) Σ (Yᵢ − m̂(Xᵢ))² / (1 − wᵢ(Xᵢ))².

**Data analysis** (female subsample, zero values removed):

1. **Exploration:** scatter plot of hip circumference against thigh length.
2. **Medians by age group:** the sample is split by the quartiles of age in months, and the median hip circumference is estimated in each group with a bootstrap normal 95% confidence interval (B = 1000).
3. **Kernel regression:**
    - `ksmooth` with a Gaussian kernel and bandwidths 50 and 100;
    - leave-one-out cross-validation over a grid of bandwidths for `ksmooth`;
    - our own implementation of the Nadaraya–Watson estimator, `nwsmooth`, with bandwidth chosen by the closed-form cross-validation proved above;
    - comparison with ordinary least squares.
4. **Local linear regression:** our own `linearsmooth`, which solves the locally weighted least-squares problem in matrix form, following Section 2.2 of [Loader (2004)](https://hdl.handle.net/10419/22186), compared with Nadaraya–Watson.

## Main results

| Age group (quartile) | Median hip circumference (mm) | Bootstrap 95% CI (mm) |
| --- | --- | --- |
| 1 | 555 | [549.3, 560.7] |
| 2 | 672 | [664.4, 679.6] |
| 3 | 792 | [782.2, 801.8] |
| 4 | 903 | [896.2, 909.8] |

- Cross-validation selects bandwidth h = 41 for `ksmooth` and h = 15 for `nwsmooth`. The `nwsmooth` grid was extended below 20 because the first optimum fell on the edge of the grid.
- Both kernel fits capture the curvature of the data, which the least-squares line misses.
- The local linear estimator (h = 40) gives a smoother curve than Nadaraya–Watson, which fluctuates more where there are few data points.

## Files

- `nonparametric_regression.Rmd`: R Markdown source with all the code.
- `report.pdf`: the rendered report, with all the figures.
- `individuals.csv`: the dataset (semicolon-separated).

## How to run

Open `nonparametric_regression.Rmd` in RStudio, with `individuals.csv` in the same folder, and knit. Only base R is used. Leave-one-out cross-validation with `ksmooth` takes a few minutes.

The notebook and the report are in Spanish.
