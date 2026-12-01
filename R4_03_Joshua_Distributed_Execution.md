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
