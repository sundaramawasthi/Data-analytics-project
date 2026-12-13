# Data Analytics on the Seattle Weather Dataset

A mini project for the **Data Analytics Lab (MCSC 0805)**, M.Tech CSE, GLA University.

The project applies the lab topics, one after another, to a single real dataset: daily weather in Seattle. Everything is in one Colab notebook, with a short interpretation written after each lab.

## Dataset

- 1,461 daily records, four years of data.
- Six columns: `date`, `precipitation`, `temp_max`, `temp_min`, `wind` and `weather` (drizzle, rain, sun, snow or fog).

## What the notebook covers

| Part | Topics |
| --- | --- |
| Python basics | Variables, conditions, loops, functions, strings, exception handling, file handling |
| Data structures | Lists, tuples, sets, dictionaries, comprehensions |
| NumPy | 1D, 2D and 3D arrays, indexing, broadcasting, matrix operations, statistics |
| Pandas | Reading CSV, TXT, Excel and web data, filtering, grouping, merging, missing values, EDA |
| Visualization | Line, bar, pie, scatter, histogram, KDE, contour, box, violin, 3D plots, heatmaps, pair plots |
| Descriptive statistics | Central tendency, spread, quartiles, skewness, kurtosis, outliers |
| Probability | Conditional probability, Bayes' theorem, independence, law of large numbers |
| Distributions | Binomial, Poisson and Normal models, Shapiro-Wilk normality test, normalization |
| Correlation | Covariance, Pearson and Spearman correlation, significance, nonlinear relationships |
| Hypothesis testing | z-test, t-tests, chi-square tests, ANOVA |

## Findings from the notebook

- Daily maximum temperature averages about 16.4 °C, and the yearly pattern is clear: warm summers and cool winters.
- The chance of a rainy day is about 0.44.
- Rain is sticky: the chance of rain tomorrow is about 0.67 if it rained today, against about 0.26 if it did not. So treating each day as independent overstates how likely a dry spell is.
- Daily maximum and minimum temperatures are strongly and positively correlated (Pearson r about 0.88).

## Files

- `Data_Analytics_Project_final.ipynb`: the complete notebook, with code, outputs and interpretations.

## How to run

1. Open the notebook in [Google Colab](https://colab.research.google.com/) (File → Upload notebook, or open it from this repository).
2. Run the cells from top to bottom.

Python libraries used: NumPy, Pandas, Matplotlib, Seaborn, SciPy.

## Author

Sundram Awasthi, M.Tech CSE (2026–28), GLA University.
