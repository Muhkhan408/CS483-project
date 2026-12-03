# FareWise — Machine Learning Report

**CS 483 Big Data Mining | Data Minerz**  
**Team:** Muhammad Khan, Omais Ahmed, Joshua Zacharia, Pawan Kumar  
**Platform:** Apache Spark (PySpark MLlib) on Databricks Serverless

Each team member worked on one part:

- **Omais:** — [individual report](https://github.com/Muhkhan408/CS483-project/blob/main/R4_02_Omais_Methodology_Regression.md)  [individual notebook](https://github.com/Muhkhan408/CS483-project/blob/omaisAhmed/01_Omais_Linear_Lasso_Serverless.ipynb).
- **Joshua:**  — [individual report](https://github.com/Muhkhan408/CS483-project/blob/main/R4_03_Joshua_Distributed_Execution.md))  [individual notebook](https://github.com/Muhkhan408/CS483-project/blob/main/descion_trees/R4NotebookJoshua/02_Joshua_Decision_Tree_Serverless.ipynb).
- **Pawan:**  — [individual report](https://github.com/Muhkhan408/CS483-project/blob/main/R4_04_Pawan_Classification_Conclusions.md)  [individual notebook](https://github.com/Muhkhan408/CS483-project/blob/main/03_Pawan_Fare_Classification_Serverless.ipynb).
- **Muhammad:**  — [individual report](https://github.com/Muhkhan408/CS483-project/blob/main/R4_01_Muhammad_Data_Weather_Collaboration.md)  [individual notebook](https://github.com/Muhkhan408/CS483-project/blob/main/04_Muhammad_Weather_Comparison_Serverless.ipynb).

- **Combined Notebook** refrence this for all final finding - [Combined Notebook](https://github.com/Muhkhan408/CS483-project/blob/main/FareWise_Requirement4_MASTER_Serverless.ipynb)
  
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
## 3. PySpark implementation and evaluation

All models were implemented with **`pyspark.ml`**. We assembled numeric features with `VectorAssembler`, fitted `StandardScaler` on training data for linear/logistic models, and left tree inputs unscaled. Models were fitted on the same **211,104 training trips** and evaluated on the same **59,247 later trips**.

| Model | Configuration / purpose |
| --- | --- |
| Training-mean baseline | Constant fare reference for regression |
| Linear Regression | Up to 60 iterations; interpretable linear baseline |
| Lasso Regression | `regParam=0.05`, L1 (`elasticNetParam=1.0`) |
| Decision Tree Regression | Depth 7, 32 bins, minimum 10 records per leaf, seed 483 |
| Logistic Regression | 50 iterations, `regParam=0.05`, L2 regularization and class weights |
| Decision Tree Classification | Depth 7, 32 bins, minimum 10 records per leaf and class weights |

**Regression metrics:** Root Mean Squared Error (RMSE), Mean Absolute Error (MAE), and R². Lower errors and higher R² are better. **Classification metrics:** accuracy, precision, recall, F1-score, ROC AUC, PR AUC, and confusion matrices. We report scores on the full held-out test split; sampled points in prediction plots are for visual interpretation only.
## 4. Regression results and original research factors

| Model | RMSE ($) ↓ | MAE ($) ↓ | R² ↑ |
| --- | ---: | ---: | ---: |
| Training-mean baseline | 11.1855 | 6.4163 | −0.0309 |
| Linear Regression | 5.2284 | 2.7147 | 0.7748 |
| Lasso Regression | 5.2523 | 2.6998 | 0.7727 |
| **Decision Tree Regression** | **4.8803** | **2.3512** | **0.8038** |

**Decision Tree Regression** produced the lowest test errors and highest R², explaining approximately 80.4% of the variation in held-out fares. Its RMSE was about 6.7% lower than Linear Regression's.

![Linear Regression predictions versus actual fares](R4assets/ml/omais_linear_predictions.png)

*Figure 1. Linear Regression test predictions compared with actual fares.*

![Decision Tree Regression predictions versus actual fares](R4assets/ml/joshua_tree_predictions.png)

*Figure 2. Decision Tree Regression predictions compared with actual fares.*

![Regression RMSE comparison](R4assets/ml/regression_model_rmse_from_spark.png)

*Figure 3. Test RMSE for the baseline and three regression models.*

### Distance, pickup time, and passenger count

Average training fare rose substantially with **Haversine straight-line distance**:

| Distance | Trips | Mean fare |
| --- | ---: | ---: |
| 0–2 km | 97,927 | $6.43 |
| 2–5 km | 76,377 | $10.19 |
| 5–10 km | 26,527 | $18.68 |
| 10–20 km | 7,957 | $34.44 |
| 20+ km | 2,316 | $51.56 |

![Fare by distance range](R4assets/ml/omais_distance_vs_fare_from_spark.png)

*Figure 4. Average fare by distance group, using the Spark training-data summary.*

Average fare also varied by **pickup hour**, from about **$13.61 at midnight** to **$10.28 at 3 p.m.** in the reported examples.

![Fare by pickup hour](R4assets/ml/omais_pickup_hour_fare.png)

*Figure 5. Average training fare by pickup hour.*

Fare did not increase consistently with **passenger count**: one passenger averaged **$10.79**, two passengers **$11.22**, five passengers **$10.77**, and six passengers **$11.65**.

![Fare by passenger count](R4assets/ml/omais_passengers_vs_fare_from_spark.png)

*Figure 6. Average training fare by passenger count.*

The regression tree assigned **0.9137** of its total feature-importance score to `distance_km`. Pickup hour and passenger count received much smaller importance values (**0.0023** and **0.0014**, respectively).

![Decision Tree Regression feature importance](R4assets/ml/joshua_regression_importance.png)

*Figure 7. Regression-tree feature importance; importance is not a causal effect.*

**Finding:** Trip distance was the strongest predictor among the features tested. Pickup hour showed some associations with fares; passenger count contributed comparatively little to the regression tree's predictions.
## 5. Classification results

The positive class is a taxi fare **above $20**, as specified in the project proposal.

| Model | Accuracy | Precision | Recall | F1 | ROC AUC | PR AUC |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| **Logistic Regression** | **93.49%** | **0.7081** | 0.8610 | **0.7771** | **0.9613** | **0.8822** |
| Decision Tree Classification | 92.64% | 0.6609 | **0.9075** | 0.7648 | 0.7375 | 0.7342 |

| Model | True positive | True negative | False positive | False negative |
| --- | ---: | ---: | ---: | ---: |
| Logistic Regression | 6,723 | 48,668 | 2,771 | 1,085 |
| Decision Tree Classification | 7,086 | 47,803 | 3,636 | 722 |

![Decision Tree Classification confusion matrix](R4assets/ml/pawan_tree_confusion_matrix.png)

*Figure 8. Confusion matrix for Decision Tree Classification.*

![Logistic Regression confusion matrix](R4assets/ml/pawan_logistic_confusion_from_spark.png)

*Figure 9. Confusion matrix for Logistic Regression.*

![Decision Tree Classification feature importance](R4assets/ml/pawan_tree_importance.png)

*Figure 10. Classification-tree feature importance.*

**Logistic Regression** had stronger F1, precision, and AUC overall. The classification tree found a larger share of expensive rides (**90.75% recall**) but produced more false positives. Class imbalance makes these trade-offs more informative than accuracy alone.
## 6. Additional weather comparison

We compared Linear Regression with **10 taxi-only inputs** against the same algorithm with **four extra weather inputs**, using the identical training/testing trips and configuration.

| Input set | RMSE ($) ↓ | MAE ($) ↓ | R² ↑ |
| --- | ---: | ---: | ---: |
| Taxi only | **5.2280** | **2.7081** | **0.7748** |
| Taxi + weather | 5.2284 | 2.7147 | 0.7748 |

![Weather versus no-weather model errors](R4assets/ml/muhammad_weather_errors.png)

*Figure 11. Held-out error comparison for Linear Regression.*

Weather did **not** meaningfully improve the linear model: RMSE increased by roughly **$0.0004**. This result is limited to these weather fields, model settings, and historical trips; it does not establish that weather never matters.
## 7. Distributed cloud execution and Spark DAGs

The team ran data preparation, feature engineering, ML training, predictions, and evaluation using **Apache Spark/PySpark MLlib on Databricks Serverless**. Cleaned and sampled data were stored as **Parquet in a Unity Catalog Volume**. Spark distributes DataFrame work across partitions; operations such as aggregations can involve **shuffle** exchanges between partitions. Model metrics were calculated on Spark prediction DataFrames, while small results were plotted in Python.

The screenshots below are **actual Databricks Serverless Query Profiles from the individual students' model-evaluation scripts**. Each reads **59,247 test predictions** and shows Spark's **Scan → Hash Aggregate → Shuffle → Hash Aggregate → Sort** execution workflow. These profiles document distributed evaluation operations rather than a separate `.fit()` training-stage DAG.

### Omais — Linear Regression evaluation

![Omais evaluation DAG](R4assets/ml/omais_ml_dag.png)

*Figure 12. Fare-group error aggregation from the Linear Regression predictions; 59,247 rows scanned.*

### Joshua — Decision Tree Regression evaluation

![Joshua evaluation DAG](R4assets/ml/joshua_ml_dag.png)

*Figure 13. Prediction-error aggregation by passenger count; 59,247 rows scanned.*

### Pawan — Decision Tree Classification evaluation

![Pawan evaluation DAG](R4assets/ml/pawan_ml_dag.png)

*Figure 14. Aggregation by actual and predicted fare class; 59,247 rows scanned.*

### Muhammad — Weather-model evaluation

![Muhammad evaluation DAG](R4assets/ml/muhammad_ml_dag.png)

*Figure 15. Wet/dry weather-model error aggregation; 59,247 rows scanned.*
## 8. Conclusions and limitations

Our experiments answered the original research question: **trip distance** showed the strongest association with taxi fare and dominated the regression tree's feature importance. **Pickup time** showed some differences in mean fare, while **passenger count** was much less informative in these models. **Decision Tree Regression** performed best at dollar-fare prediction (**RMSE $4.8803, R² 0.8038**). For the additional above-$20 task, **Logistic Regression** performed best overall (**93.49% accuracy, F1 0.7771, ROC AUC 0.9613**). Adding weather did not materially improve Linear Regression.

Limitations include the approximate straight-line distance (not driving distance), historical rather than current taxi data, an approximately 0.5% sample, a single chronological train/test split, and general hourly weather measurements. Feature importance and group averages indicate predictive associations, **not causation**. Testing more time periods, traffic conditions, and road distances could improve future models.
## 9. Team collaboration and project evidence

| Student | Main contribution |
| --- | --- |
| **Muhammad Khan** | Shared train/test data preparation, weather comparison, and combined report |
| **Omais Ahmed** | Linear and Lasso Regression; distance, time, and passenger analyses |
| **Joshua Zacharia** | Decision Tree Regression, prediction analysis, and feature importance |
| **Pawan Kumar** | Logistic Regression and Decision Tree Classification; classification evaluation |

**Code and collaboration records:** [GitHub repository](https://github.com/Muhkhan408/CS483-project) · [Commit history](https://github.com/Muhkhan408/CS483-project/commits/main) · [Pull-request history](https://github.com/Muhkhan408/CS483-project/pulls?q=is%3Apr+state%3Aclosed) · [Contributor history](https://github.com/Muhkhan408/CS483-project/graphs/contributors) · [Jira Kanban board](https://uic-team-teotrn2i.atlassian.net/jira/software/projects/SCRUM/boards/1?filter=&groupBy=none)

![Data Minerz Jira Kanban board](R4assets/ml/jira_board_requirement4.png)

*Figure 16. Data Minerz Jira board on December 1, 2026: 19 Done, 1 In Progress (`SCRUM-21` — final ML report), and 0 To Do.*
