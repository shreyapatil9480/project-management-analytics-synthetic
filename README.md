# Project Management Analytics

This repository demonstrates a complete data analytics project designed for aspiring **business analysts**, **program managers**, and **data analysts**. It includes a synthetic dataset, exploratory data analysis with visualizations, and a predictive model to classify project success.

## Dataset

The dataset (`project_management_dataset.csv`) is synthetic and contains 500 projects with the following columns:

| Column | Description |
|---|---|
| `project_id` | Unique project identifier |
| `start_date` | Project start date (YYYY-MM-DD) |
| `end_date` | Project end date (YYYY-MM-DD) |
| `duration_days` | Duration of the project in days |
| `planned_budget` | Planned budget in USD |
| `actual_budget` | Actual spending in USD |
| `team_size` | Number of team members |
| `num_tasks` | Number of tasks or deliverables |
| `percent_complete_by_deadline` | Percentage of work completed by the project's deadline |
| `customer_satisfaction` | Satisfaction score on a 1–5 scale |
| `risk_rating` | Categorical risk assessment (`Low`, `Medium`, `High`) |
| `complexity` | Categorical complexity level (`Simple`, `Moderate`, `Complex`) |
| `project_success` | Binary indicator (`1` for success, `0` for failure) |

Project success is defined based on cost control, completion percentage, and risk/complexity levels. Although synthetic, the dataset mimics real-world factors that influence whether a project meets its goals.

## Notebook

The Jupyter notebook (`project_management_analysis.ipynb`) provides step-by-step analysis:

1. **Import and inspect the data** — Load the CSV, parse dates, and examine basic statistics.
2. **Exploratory Data Analysis (EDA)** — Visualize relationships like planned versus actual budget and examine distributions across team sizes and risk ratings.
3. **Correlation analysis** — View a correlation heatmap to spot linear relationships among numeric variables.
4. **Predictive modeling** — Prepare the data with one-hot encoding, split into training and testing sets, and train a logistic regression model. The model's performance is summarized with a classification report and confusion matrix.

## Getting Started

1. **Clone the repository** or download the files directly from GitHub.
2. Install required dependencies using `pip`:

```bash
pip install -r requirements.txt
```

3. Launch Jupyter Notebook and open `project_management_analysis.ipynb`:

```bash
jupyter notebook project_management_analysis.ipynb
```

4. Run the cells sequentially to reproduce the analysis.

## Requirements

The project was developed with the following Python packages:

```
pandas
numpy
matplotlib
seaborn
scikit-learn
jupyter
```

These dependencies are listed in `requirements.txt` for convenience.

## Extending the Project

This project is intentionally open-ended and can be extended in many ways:

- **Feature engineering**: Create new variables (e.g., budget variance percentages) or aggregate existing ones.
- **Alternative models**: Try decision trees, random forests, gradient boosting, or neural networks to potentially improve classification performance.
- **Hyperparameter tuning**: Use cross-validation and grid search to find optimal model parameters.
- **Scenario analysis**: Adjust the synthetic data generation process to simulate different business contexts, such as tighter budgets, larger teams, or different risk distributions.

The goal is to showcase your analytical and modeling skills with a complete, ready-to-run example.
