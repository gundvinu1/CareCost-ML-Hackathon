# 4. Decision tree, bagging, RF (12%)

Trained both DecisionTreeRegressor and Classifier, BaggingRegressor and Classifier, and RandomForestRegressor and Classifier. Depth tuned through 5-fold CV over 3,5,7,unlimited; best regression depth 7, classification depth 3. Top tree splits plotted. Bagging/RF regression OOB R² = 0.556/0.584; classification OOB accuracy = 0.883/0.881 and OOB AUC = 0.719/0.718. Both tasks include feature importance plots, model comparisons and OOB scores.

[CareCost_Complete.ipynb](../CareCost_Complete.ipynb)

![plots/07_tree_reg.png](../plots/07_tree_reg.png)

![plots/07_tree_clf.png](../plots/07_tree_clf.png)

![plots/08_bag_importance_reg.png](../plots/08_bag_importance_reg.png)

![plots/08_bag_importance_clf.png](../plots/08_bag_importance_clf.png)

![plots/08_rf_importance_reg.png](../plots/08_rf_importance_reg.png)

![plots/08_rf_importance_clf.png](../plots/08_rf_importance_clf.png)

[reports/tuning_results.csv](../reports/tuning_results.csv)
