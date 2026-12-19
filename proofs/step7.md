# 7. Model evaluation and selection (12%)

A single table compares each model's five-fold R² or AUC mean ± std and 800-row holdout regression RMSE, MAE, R² or classification accuracy, precision, recall, F1, ROC-AUC. Selection uses OOF: equal log ElasticNet/Lasso ensemble and equal XGBoost/engineered logistic/plain logistic ensemble. Local holdout RMSE 48.64k, MAE 21.64k, R² 0.6870, AUC 0.7406, Gini 0.4813, combined 58.41. Threshold 0.1080 picked on OOF for ≥70% recall; holdout recall 62.5%, precision 23.3%, F1 .339. Confusion matrix [[506,198],[36,60]], ROC and residual plots. Final models refit on all 4000 train rows. Test predictions are probabilities and claims, not thresholded labels. Official score still unknown.

[CareCost_Complete.ipynb](../CareCost_Complete.ipynb)

[reports/model_comparison.csv](../reports/model_comparison.csv)

[reports/metrics.json](../reports/metrics.json)

![plots/12_residuals.png](../plots/12_residuals.png)

![plots/13_roc_confusion.png](../plots/13_roc_confusion.png)

[reports/subgroup_metrics.csv](../reports/subgroup_metrics.csv)
