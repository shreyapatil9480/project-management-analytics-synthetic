## Analysis Summary

This summary highlights key findings and model performance from the project management analytics project.

### Dataset Overview

- 500 synthetic projects with attributes like duration, budget, team size, number of tasks, percent complete by the deadline, customer satisfaction, risk rating (`Low`, `Medium`, `High`), complexity (`Low`, `Medium`, `High`), and a binary `project_success` flag.
- The dataset is imbalanced: only around 13% of projects are marked successful.
- Budgets range from around $50k to $500k and durations from 30 to 200 days.

### Exploratory Analysis Insights

- Planned and actual budgets are highly correlated (~0.97), which makes sense because the synthetic generation added noise to the planned values.
- Higher customer satisfaction scores and greater percent complete by the deadline correspond to higher success rates.
- Low risk ratings and low complexity categories align with higher project success.

### Predictive Modeling

- A baseline logistic regression model was trained using the numeric and categorical features. The model achieved **86% accuracy** on a hold‑out test set. Due to the class imbalance, it predicts unsuccessful projects more easily than successful ones, and its macro‑average F1‑score was **0.64**.
- A random forest classifier improved performance slightly, reaching **88% accuracy** and a macro‑average F1‑score of **0.72**. It captured the minority class better but still misclassified some successful projects.

### Recommendations

- Address class imbalance using techniques such as SMOTE, oversampling, or class‑weighted algorithms to improve recall for successful projects.
- Try other algorithms (e.g., gradient boosting machines) and perform hyperparameter tuning to optimize performance.
- Analyze feature importances (e.g., from the random forest) to understand which factors most strongly influence project success.
