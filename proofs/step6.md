# 6. ANN (10%)

Built sklearn MLPRegressor (48,24 ReLU units, standardized regression target) and MLPClassifier (32,16 ReLU units); inputs scaled inside preprocessing, internal validation_fraction=.15, early_stopping=True, patience 15, max_iter=300. Plotted training loss and internal validation score per epoch for each target, five-fold R² 0.635 ± 0.113, AUC 0.689 ± 0.038. RF R² 0.580 ± 0.117, AUC 0.718 ± 0.019; XGB R² 0.626 ± 0.122, AUC 0.741 ± 0.013. ANN was compared, not chosen solely for complexity.

[CareCost_Complete.ipynb](../CareCost_Complete.ipynb)

![plots/11_mlp_learning_reg.png](../plots/11_mlp_learning_reg.png)

![plots/11_mlp_learning_clf.png](../plots/11_mlp_learning_clf.png)

[reports/model_comparison.csv](../reports/model_comparison.csv)
