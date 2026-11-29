**FareWise — Taxi Data EDA**

**Student:** Omais  
**Dataset:** NYC Taxi Fare Prediction, `train.csv`  
**Tool:** PySpark in Databricks Serverless
**Repository:** [CS483-project](https://github.com/Muhkhan408/CS483-project/tree/main)

**What I did**

I used Spark to explore our full taxi dataset before modeling. I checked fares, passenger counts, pickup coordinates, missing values, data types, timestamps, and possible duplicate keys. I also made a fare distribution graph.

**Main results**

- Original dataset: **55,423,856 taxi records**.
- Average fare before cleaning: about **$11.35**. Median fare: **$8.50**.
- Fare values ranged from **-$300** to **$93,963.36**, which shows some records are unusual or wrong.
- Passenger counts ranged from **0 to 208**. Some coordinates were also outside a reasonable NYC area.
- **376 records** were missing drop-off coordinates.
- No nonempty numeric values failed the tested type conversions. No unexpected pickup timestamp formats were found.

**Fare distribution**

![Taxi fare distribution](https://github.com/Muhkhan408/CS483-project/blob/omaisAhmed/taxi_fare_histogram.png)

Most trips have lower fares, but a smaller number have much higher fares. We used Spark to count the fare groups and plotted the smaller summary using Matplotlib.

**Outliers and cleaning**

We used the IQR method to check fares. The approximate quartiles were **$6.10** and **$12.90**. This method flagged **4,474,493 records** outside the chosen range of **$0 to $23.10**. Some expensive trips could be real, so we did not remove all IQR outliers.

For our cleaned data, we kept fares **greater than $0 and no more than $500**, passenger counts from **1 to 6**, and pickup/drop-off coordinates within our chosen NYC-area bounds. The notebook reported **54,033,700 records after cleaning**, meaning **1,390,156 were removed**. The location limits and $500 fare cutoff are our project choices, not official rules, and may remove some valid trips.

**Duplicate investigation**

The duplicate-key check found **one key used twice**. When we viewed both records, their fares were **$10.00** and **$7.50**, and their pickup locations were different. We kept them because they are not identical records. This check does not prove there are no full-row duplicates elsewhere.

**Feature scaling**

We checked minimum, maximum, and standard deviation for fare, passenger count, and pickup coordinates. Their scales are different. We do not need to scale them for EDA. For future regression models, we may scale input features after splitting training and testing data. Decision trees do not need scaling. Fare is the prediction target, not an input to a scaler.

**Databricks execution DAG**

![Omais Spark execution DAG](https://github.com/Muhkhan408/CS483-project/blob/omaisAhmed/omais_dag.jpg)

This Query Profile graph shows Spark scanning and aggregating the large taxi dataset, including a shuffle step. It is evidence of work executed in Databricks Serverless.

**Main takeaway**

We need cleaning before using this dataset for machine learning. We should also be careful not to treat every high fare as a mistake.

**GitHub work**

This work belongs in our team's [GitHub repository](https://github.com/Muhkhan408/CS483-project/tree/main). After my notebook and report are pushed on my own branch, I will add the real branch and PR links here.

- My branch: [add actual link]
- My reviewed pull request: [add actual link]
