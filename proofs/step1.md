# 1. EDA & data quality (10%)

We completed and executed EDA using the 4,000 organizer training rows. We tabulated missingness and plotted target histograms (raw and log1p), feature distributions, category frequencies, outlier box plots, smoker × BMI groups and a Pearson correlation heatmap. Written insights: (1) BMI has 175 missing values (4.375%); (2) annual_claim_k skewness is 6.18, max ₹1775.9k, mean ₹78.0k, so preserve legitimate catastrophic claims and compare log vs raw; (3) 479/4000 (11.975%) hospitalised, so use stratified CV and AUC/recall; (4) smokers average ₹126.5k vs ₹65.2k for non-smokers; (5) obese smokers average ₹321.4k vs ₹85.0k for obese non-smokers; (6) age correlates 0.416 and chronic conditions 0.377 with claims; (7) no duplicate IDs/rows and exclude ID. See the notebook outputs and plots.

[CareCost_Complete.ipynb](../CareCost_Complete.ipynb)

[reports/eda_insights.md](../reports/eda_insights.md)

![plots/01_eda_targets.png](../plots/01_eda_targets.png)

![plots/02_numeric_distributions.png](../plots/02_numeric_distributions.png)

![plots/03_categorical_distributions.png](../plots/03_categorical_distributions.png)

![plots/04_outliers.png](../plots/04_outliers.png)

![plots/05_correlations.png](../plots/05_correlations.png)

![plots/06_smoker_bmi.png](../plots/06_smoker_bmi.png)
