# NYC Airbnb Price Optimization — Big Data Analytics & MLOps Using Spark

## Overview
A scalable big data pipeline built on Apache Spark and Databricks that predicts optimal nightly pricing for NYC Airbnb listings using Gradient-Boosted Trees, K-Means clustering, and MLflow experiment tracking.


## Dataset
[New York City Airbnb Open Data (2019)](https://www.kaggle.com/datasets/dgomonov/new-york-city-airbnb-open-data) — 49,000+ listings with features including location, room type, price, availability, and review history.

## Project Structure
| Phase | Description |
|-------|-------------|
| Phase 1 | Problem Definition & Dataset Selection |
| Phase 2 | Data Ingestion & Preprocessing (Spark SQL) |
| Phase 3 | Exploratory Data Analysis & Visualization |
| Phase 4 | Predictive Modeling (GBT Regression, Random Forest, K-Means) |
| Phase 5 | MLOps — Automated Pipelines & MLflow Tracking |
| Phase 6 | Business Insights & Recommendations |

## Tech Stack
- **Platform:** Databricks (Serverless)
- **Big Data:** Apache Spark (PySpark), Spark SQL
- **ML:** Spark MLlib — GBTRegressor, RandomForestClassifier, KMeans
- **MLOps:** MLflow (experiment tracking, model registry)
- **Storage:** Databricks Unity Catalog (Delta tables)
- **Visualization:** Matplotlib, Seaborn

## Key Results
| Model | Metric | Result |
|-------|--------|--------|
| GBT Regression | RMSE (price $) | $107.86 |
| GBT Regression | R² | 0.61 |
| Random Forest | Accuracy | 73.4% |
| Random Forest | Weighted F1 | 0.695 |
| K-Means | Best K (Silhouette) | 6 (0.389) |

## How to Run
1. Import the `.ipynb` notebook into your Databricks workspace
2. Attach to a Serverless cluster
3. Update the data path: `df = spark.read.table("workspace.default.ab_nyc_2019")`
4. Set the MLflow temp path: `os.environ["MLFLOW_DFS_TMP"] = "/Volumes/<catalog>/<schema>/<volume>"`
5. Run all cells top to bottom

## Business Impact
The GBT model gives Airbnb hosts an automated, data-driven Optimal Daily Rate (ODR) recommendation — reducing revenue leakage from underpricing and lost bookings from overpricing. Six K-Means segments identify distinct listing personas to enable targeted pricing strategies by neighborhood and host type.
