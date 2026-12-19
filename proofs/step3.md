# 3. Regression family (12%)

Trained plain and engineered linear regression, unregularized degree-2 polynomial regression, polynomial Ridge, Ridge, Lasso and ElasticNet. Compared raw and log1p targets with fold-local smearing correction; all metrics computed back in ₹k. Five-fold R²: plain linear 0.393 ± 0.057, polynomial 0.453 ± 0.119, Ridge raw 0.627 ± 0.116 and log 0.673 ± 0.108, Lasso raw 0.620 ± 0.111 and log 0.677 ± 0.115, ElasticNet raw 0.600 ± 0.090 and log 0.678 ± 0.115. Read standardized Ridge and logistic coefficients (obese_bmi +36.76 on claim scale; alcohol_Regular +0.321 and exercise_days_wk −0.406 on logistic log-odds scale); correlated features and observational associations limit causal interpretation. Plain, engineered and class-weighted logistic regressions were fitted; engineered logistic AUC 0.741 ± 0.025. See executed coefficient tables and all metrics.

[CareCost_Complete.ipynb](../CareCost_Complete.ipynb)

[reports/model_comparison.csv](../reports/model_comparison.csv)

[study.py](../study.py)
