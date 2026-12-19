# 8. Final model card and prediction app (6%)

Model card documents organizer data, model choices, holdout metrics, limitations, subgroup fairness, intended use and human review. Streamlit loads saved pipelines and returns both target predictions for a profile, wellness threshold, and illustrative premium markup. The saved demo scenario compares two profiles. The 52-year-old smoker with BMI 33 and 2 chronic conditions has modeled claim ₹644.1k and risk 64.4%; non-smoker scenario ₹168.5k and 32.4%. Premium comparison uses a 20% markup and states limitations; no causal claim or real pricing.

[CareCost_Complete.ipynb](../CareCost_Complete.ipynb)

[reports/model_card.md](../reports/model_card.md)

[streamlit_app.py](../streamlit_app.py)

[reports/demo_scenario.json](../reports/demo_scenario.json)
