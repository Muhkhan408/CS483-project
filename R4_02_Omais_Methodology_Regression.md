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

![Linear Regression predictions versus actual fares](../../R4assets/ml/omais_linear_predictions.png)

*Figure 1. Linear Regression test predictions compared with actual fares.*

![Decision Tree Regression predictions versus actual fares](../../R4assets/ml/joshua_tree_predictions.png)

*Figure 2. Decision Tree Regression predictions compared with actual fares.*

![Regression RMSE comparison](../../R4assets/ml/regression_model_rmse_from_spark.png)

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

![Fare by distance range](../../R4assets/ml/omais_distance_vs_fare_from_spark.png)

*Figure 4. Average fare by distance group, using the Spark training-data summary.*

Average fare also varied by **pickup hour**, from about **$13.61 at midnight** to **$10.28 at 3 p.m.** in the reported examples.

![Fare by pickup hour](../../R4assets/ml/omais_pickup_hour_fare.png)

*Figure 5. Average training fare by pickup hour.*

Fare did not increase consistently with **passenger count**: one passenger averaged **$10.79**, two passengers **$11.22**, five passengers **$10.77**, and six passengers **$11.65**.

![Fare by passenger count](../../R4assets/ml/omais_passengers_vs_fare_from_spark.png)

*Figure 6. Average training fare by passenger count.*

The regression tree assigned **0.9137** of its total feature-importance score to `distance_km`. Pickup hour and passenger count received much smaller importance values (**0.0023** and **0.0014**, respectively).

![Decision Tree Regression feature importance](../../R4assets/ml/joshua_regression_importance.png)

*Figure 7. Regression-tree feature importance; importance is not a causal effect.*

**Finding:** Trip distance was the strongest predictor among the features tested. Pickup hour showed some associations with fares; passenger count contributed comparatively little to the regression tree's predictions.
