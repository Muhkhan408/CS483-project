**FareWise — Exploratory Data Analysis and Data Cleaning**

**Course:** CS 483 — Requirement 3  
**Team:** Data Minerz  
**Environment:** PySpark on Databricks Serverless
**GitHub repository:** [CS483-project](https://github.com/Muhkhan408/CS483-project/tree/main)

**1. Overview and teamwork**

Our project uses NYC taxi trips, historical NYC weather, and NYC taxi zone boundaries. We used Spark to explore the data, check errors, look for outliers, and decide how to clean it. Spark ran the large checks and groupings in Databricks. For graphs, we only brought small grouped results into Matplotlib.

Each team member worked on one part:

- **Omais:** Taxi data EDA and cleaning — [individual report](https://github.com/Muhkhan408/CS483-project/edit/main/Omais_EDA.md)  [individual notebook](https://github.com/Muhkhan408/CS483-project/blob/main/Omais_Taxi_EDA.ipynb).
- **Joshua:** Historical weather EDA — [individual report](https://github.com/Muhkhan408/CS483-project/edit/main/Joshua_EDA.md)  [individual notebook](https://github.com/Muhkhan408/CS483-project/blob/main/Joshua_Weather_EDA.ipynb).
- **Pawan:** Taxi Zones GeoJSON EDA — [individual report](https://github.com/Muhkhan408/CS483-project/edit/main/Pawan_EDA.md)  [individual notebook](https://github.com/Muhkhan408/CS483-project/blob/main/Pawan_GeoJSON_EDA.ipynb).
- **Muhammad:** Final taxi-weather dataset EDA — [individual report](https://github.com/Muhkhan408/CS483-project/edit/main/Muhammad_EDA.md)  [individual notebook](https://github.com/Muhkhan408/CS483-project/blob/main/Muhammad_Integration_EDA.ipynb).

The notebooks contain the executed code and results. GitHub commits, branch history, and reviewed pull requests are needed as separate evidence of individual contributions.

All findings can be verified on combined version that has the updates [combined notebook](https://github.com/Muhkhan408/CS483-project/blob/main/FareWise_Requirement3_Combined_EDA.ipynb)

**2. Taxi data — Omais**

We started with **55,423,856 taxi records**. We checked fares, passenger counts, coordinates, timestamps, missing values, and repeated keys. The average fare before cleaning was about **$11.35**, and the median was **$8.50**. We found **376 records with missing drop-off coordinates**, fares as low as **-$300** and as high as **$93,963.36**, and invalid passenger counts and coordinates.

The IQR method flagged **4,474,493 fare outliers**. We did not delete every one, because some expensive trips are real. We instead used our chosen cleaning rules: positive fares no more than **$500**, passenger counts from **1 to 6**, and pickup/drop-off coordinates within a chosen NYC-area range. This left **54,033,700 records** and removed **1,390,156**.

We also found one taxi key that appears twice. The two trips had different fares and locations, so we kept them. The key is not perfectly unique.

![Original taxi fare distribution](https://github.com/Muhkhan408/CS483-project/blob/omaisAhmed/taxi_fare_histogram.png)

**3. Weather data — Joshua**

The weather dataset contains **56,928 hourly records** from **2009 to mid-2015**. The average temperature was **12.18°C**, with values from **-19.1°C to 39.2°C**. The checks found no missing values, repeated hours, invalid numeric types, or negative rain/snow/wind measurements.

The IQR check found **zero temperature outliers**, **1,481 wind-speed outliers**, and **7,696 precipitation outliers**. All **7,696 wet hours** were flagged for precipitation because the first and third quartiles were both zero. We kept these real weather readings. After basic validation, **all 56,928 rows remained**.

![Weather temperature distribution](assets/weather_temperature.png)

**4. Taxi Zones GeoJSON — Pawan**

We loaded **263 geographic features** containing **260 unique zone IDs**. This dataset is different from our CSV files because it contains nested geographic coordinate arrays and `MultiPolygon` shapes. There were no missing values in the fields we checked, and all **263 features** passed the basic geographic checks.

The IQR method found **15 large-area outliers** and **9 boundary-length outliers**. We kept them because a large zone can be valid. Location ID **103** appeared three times and ID **56** appeared twice. Those rows share names but have different geographic areas, so we kept them as likely separate pieces of the same zones. We have **not** joined the GeoJSON zones to all taxi records.

![Taxi zone counts by borough](https://github.com/Muhkhan408/CS483-project/blob/pawanKumar/taxi_zones_borough.png)

![GeoJSON polygon parts](https://github.com/Muhkhan408/CS483-project/blob/pawanKumar/taxi_zones_polygon_parts.png)

**5. Cleaned taxi-weather data — Muhammad**

The final combined Parquet dataset has **54,033,700 rows and 15 columns**. We found **no missing values in any column**, **no incorrect pickup/weather-hour matches**, and **no records breaking the tested fare or passenger cleaning rules**. The average fare was about **$11.32** and the median was **$8.50**.

A full repeated-key check again found one repeated taxi key. The IQR method flagged **4,343,487 fare values** but no temperature outliers. We kept valid high fares within our chosen **$500** maximum. We also found **709 fares below $2.50** and kept them for now.

![Final fare distribution](https://github.com/Muhkhan408/CS483-project/blob/asjadKhan/final_fare_histogram.png)

**Wet and dry weather comparison:** Dry hours accounted for **46,750,755 trips** with an average fare of **$11.34**. Wet hours accounted for **7,282,945 trips** with an average fare of **$11.16**. Both had a median of **$8.50**. This difference is small and does not prove weather caused it.

![Average fare: wet vs dry](https://github.com/Muhkhan408/CS483-project/blob/asjadKhan/wet_vs_dry_fares.png)

**6. Cleaning and future preprocessing**

Our main cleaning steps were to convert numeric types, validate timestamps, filter invalid fares/passengers/coordinates, and match taxi pickup hours with hourly weather. We stored the final combined data as Parquet. These filters are project choices; they could remove some unusual but valid trips.

We explicitly checked feature ranges and scales. We did not scale data during EDA. Some future regression models may need standardized input features; decision trees generally do not. Any scaling will be fitted on training data only.

**7. Databricks execution DAG evidence**

The following screenshots came from completed Databricks Serverless Query Profiles. They show real execution plans, including scan, filter, aggregation, shuffle, and join operations. Serverless Query Profiles are execution DAGs, but they are not screenshots of the classic Spark UI. We will confirm that this format is acceptable to the instructor if required.

**Taxi dataset (Omais)** — large scan and aggregation over about 55 million rows.

![Omais query execution DAG](https://github.com/Muhkhan408/CS483-project/blob/omaisAhmed/omais_dag.jpg)

**Weather dataset (Joshua)** — weather scan, filter, grouping, and shuffle.

![Joshua query execution DAG](assets/joshua_dag.jpg)

**Taxi Zones GeoJSON (Pawan)** — geographic-data processing and an ID-check join.

![Pawan query execution DAG](https://github.com/Muhkhan408/CS483-project/blob/pawanKumar/pawan_dag.jpg)

**Integrated dataset (Muhammad)** — aggregation across roughly 54 million taxi-weather rows.

![Muhammad query execution DAG](https://github.com/Muhkhan408/CS483-project/blob/asjadKhan/muhammad_dag.jpg)

**8. Main findings and limitations**

- Taxi fares contain both clearly invalid records and unusually high values that could be real.
- Weather data passed our quality checks; unusual rainy or windy hours were retained.
- GeoJSON gave us a different data structure and useful areas for future maps, but we have not yet connected the zones to individual taxi trips.
- The fare-above-$20 group is much smaller than the fare-at-or-below-$20 group, which matters for classification.
- The wet/dry fare comparison alone cannot tell us whether weather improves prediction. We will test that later.
- The taxi trips are historical (2009–2015), and current geographic boundaries may not exactly match every older trip.

**9. GitHub collaboration evidence**

Our team repository is [CS483-project](https://github.com/Muhkhan408/CS483-project/tree/main). The repository has space for our code, notebooks, reports, plots, and DAG screenshots.

- [View branches](https://github.com/Muhkhan408/CS483-project/branches)
- [View pull requests](https://github.com/Muhkhan408/CS483-project/pulls)
- [View main branch commit history](https://github.com/Muhkhan408/CS483-project/commits/main)

We will keep the Kanban tasks updated and match each GitHub username to the team member's name or UIC netID in the README. We will only mark work as reviewed or merged after it actually happens.
