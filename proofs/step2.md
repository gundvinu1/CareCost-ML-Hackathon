# 2. Features & leak-free pipeline (10%)

We implement a sklearn Pipeline containing a fold-fitted Features transformer and ColumnTransformer. BMI missing flag, BMI bands, age bands, smoker × obese, age/chronic and smoking interactions are built inside the transformer. Median numeric and mode categorical imputation, StandardScaler, OneHotEncoder(handle_unknown='ignore') fit on training folds only. Drop id, annual_claim_k and hospitalised from X. Hold out 800 records; use the remaining 3200 with five stratified folds, seed 42. Class weights are tested and a wellness threshold selected on OOF probabilities, not test labels. XGBoost uses an inner training-only early-stop split. The sample file is format only.

[CareCost_Complete.ipynb](../CareCost_Complete.ipynb)

[carecost.py](../carecost.py)

[study.py](../study.py)
