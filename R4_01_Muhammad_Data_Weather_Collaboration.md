# FareWise — Machine Learning Report

**CS 483 Big Data Mining | Data Minerz**  
**Team:** Muhammad Khan, Omais Ahmed, Joshua Zacharia, Pawan Kumar  
**Platform:** Apache Spark (PySpark MLlib) on Databricks Serverless

## 1. Research question and methodology

Our project proposal asks:

> What role does the distance of the trip, the time at which the trip was picked up and the number of passengers in the taxi play in determining the fare in New York city? What is the degree of accuracy of such prediction using machine learning?

We address this question by predicting the **fare amount in dollars (regression)** and classifying trips as **above $20 or $20 and below (classification)**. We also compare regression models with and without weather features to test whether weather improves prediction accuracy.

We use Linear Regression and Lasso as linear baselines, Decision Tree Regression to capture nonlinear relationships, and Logistic Regression and Decision Tree Classification for the $20 fare threshold. Regression is suitable because the target fare is numeric; classification answers a separate binary fare-cost question. Comparing linear and tree methods reveals whether more flexible relationships improve predictions.
## 2. Data, features, and experimental setup

The project catalog contains three sources: **NYC Taxi Fare Prediction** (55,423,856 rows, CSV), **historical NYC hourly weather** (56,928 rows, CSV), and **NYC Taxi Zones** (263 GeoJSON geographic features). Cleaning and joining the taxi and weather data in Requirement 3 produced **54,033,700 trip records** in Parquet. The GeoJSON source was explored during EDA but was not needed for these trip-level models.

We selected a reproducible sample (seed `483`) and saved it to Parquet so every student used the same observations. The sample was split chronologically, with trips before January 1, 2014 (UTC interpretation used by the notebook) for training and later trips for testing.

| Data | Trips |
| --- | ---: |
| Cleaned taxi-weather source | 54,033,700 |
| Sample selected for ML | 270,351 |
| Training trips | 211,104 |
| Testing trips | 59,247 |

The split prevents the same sampled trip from appearing in both sets. The classification target has **19,732 above-$20 trips** in training and **7,808** in testing; we used training-derived class weights and metrics beyond accuracy to account for imbalance.

| Feature group | Features | Why selected |
| --- | --- | --- |
| Distance | `distance_km` (Haversine) | Approximates trip length, central to the research question |
| Time | `pickup_hour`, `pickup_dayofweek`, `pickup_month`, `pickup_year` | Represents time-of-day, weekly, seasonal, and yearly patterns |
| Passengers | `passenger_count` | Tests the proposal's passenger-count factor |
| Location | Pickup/drop-off latitude and longitude | Captures differences between trip origins and destinations |
| Weather (additional test) | Temperature, precipitation, snowfall, wind speed | Tests whether hourly weather improves predictions |

The taxi-only model uses **10 predictors**; the weather model adds **4**, for **14 predictors**. Regression predicts `fare_amount`. Classification predicts `high_fare = 1` when `fare_amount > 20`. The target fare and derived label are not used as predictors.

The cleaned data, frozen sample, and train/test Parquet files are stored in a Databricks Unity Catalog Volume under `/Volumes/workspace/default/farewise_data/`. We used Spark DataFrames for preparation and checked the saved data for required fields and nulls.
## 6. Additional weather comparison

We compared Linear Regression with **10 taxi-only inputs** against the same algorithm with **four extra weather inputs**, using the identical training/testing trips and configuration.

| Input set | RMSE ($) ↓ | MAE ($) ↓ | R² ↑ |
| --- | ---: | ---: | ---: |
| Taxi only | **5.2280** | **2.7081** | **0.7748** |
| Taxi + weather | 5.2284 | 2.7147 | 0.7748 |

![Weather versus no-weather model errors](../../R4assets/ml/muhammad_weather_errors.png)

*Figure 11. Held-out error comparison for Linear Regression.*

Weather did **not** meaningfully improve the linear model: RMSE increased by roughly **$0.0004**. This result is limited to these weather fields, model settings, and historical trips; it does not establish that weather never matters.
## 9. Team collaboration and project evidence

| Student | Main contribution |
| --- | --- |
| **Muhammad Khan** | Shared train/test data preparation, weather comparison, and combined report |
| **Omais Ahmed** | Linear and Lasso Regression; distance, time, and passenger analyses |
| **Joshua Zacharia** | Decision Tree Regression, prediction analysis, and feature importance |
| **Pawan Kumar** | Logistic Regression and Decision Tree Classification; classification evaluation |

**Code and collaboration records:** [GitHub repository](https://github.com/Muhkhan408/CS483-project) · [Commit history](https://github.com/Muhkhan408/CS483-project/commits/main) · [Pull-request history](https://github.com/Muhkhan408/CS483-project/pulls?q=is%3Apr+state%3Aclosed) · [Contributor history](https://github.com/Muhkhan408/CS483-project/graphs/contributors) · [Jira Kanban board](https://uic-team-teotrn2i.atlassian.net/jira/software/projects/SCRUM/boards/1?filter=&groupBy=none)

![Data Minerz Jira Kanban board](../../R4assets/ml/jira_board_requirement4.png)

*Figure 16. Data Minerz Jira board on December 1, 2026: 19 Done, 1 In Progress (`SCRUM-21` — final ML report), and 0 To Do.*
