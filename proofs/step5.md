# 5. Boosting (12%)

AdaBoost and XGBoost trained for both targets. Explicit 5-fold hyperparameter grids selected learning rates and estimator counts/depth. AdaBoost best 30 regression rounds and 80 classification rounds at 0.05 learning rate; standard AdaBoost has no native early stopping, so iteration counts were selected by CV and staged validation performance plotted. XGBoost used internal holdout early stopping (patience 25) within each training fold, refitting with best round count; selected holdout-development fit 99 regression / 89 classification rounds. XGB CV R² 0.626 ± 0.122, AUC 0.741 ± 0.013; learning curves and tuning results attached in repository.

[CareCost_Complete.ipynb](../CareCost_Complete.ipynb)

[reports/tuning_results.csv](../reports/tuning_results.csv)

![plots/09_xgb_learning_reg.png](../plots/09_xgb_learning_reg.png)

![plots/09_xgb_learning_clf.png](../plots/09_xgb_learning_clf.png)

![plots/10_ada_stages_reg.png](../plots/10_ada_stages_reg.png)

![plots/10_ada_stages_clf.png](../plots/10_ada_stages_clf.png)
