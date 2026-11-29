**FareWise — Taxi and Weather Integration EDA**

**Student:** Muhammad  
**Dataset:** Final taxi-weather Parquet dataset  
**Tool:** PySpark in Databricks Serverless
**Repository:** [CS483-project](https://github.com/Muhkhan408/CS483-project/tree/main)

**What I did**

I explored the cleaned taxi data after it was joined with hourly weather. I checked the final record count, data types, missing values, repeated keys, fare outliers, and the pickup-hour match. I also compared taxi fares during wet and dry weather.

**Main results**

- Final dataset: **54,033,700 rows and 15 columns**.
- The null check found **zero missing values in all 15 columns**.
- Average fare: **$11.32**; median fare: **$8.50**; standard deviation: about **$9.61**.
- Fares ranged from **$0.01 to $500.00** after our cleaning rules.
- **5,519,728 trips** cost more than $20, while **48,513,972** cost $20 or less. The classes are not balanced.
- **709 trips** cost less than $2.50. We kept them because a low fare alone does not prove the record is wrong.

**Fare distribution after cleaning**

![Final fare distribution](https://github.com/Muhkhan408/CS483-project/blob/asjadKhan/final_fare_histogram.png)

**Outliers and quality checks**

The IQR test flagged **4,343,487 fare outliers** and **zero temperature outliers**. We did not remove every high fare, because some can be real trips. The earlier cleaning process only removed fares greater than **$500** in addition to the other quality filters.

The full repeated-key check found **one repeated key**, consistent with the taxi EDA. We also found **zero mismatches** between each pickup hour and its stored weather hour, **zero invalid fares under the tested rules**, and **zero invalid passenger counts under the tested rules**.

**Does rain change fares?**

- Dry: **46,750,755 trips**, average fare **$11.34**, median **$8.50**.
- Wet: **7,282,945 trips**, average fare **$11.16**, median **$8.50**.

![Average fare in wet and dry hours](https://github.com/Muhkhan408/CS483-project/blob/asjadKhan/wet_vs_dry_fares.png)

The difference is small. It does not prove that rain causes a fare change, and we still need machine learning to test whether weather helps prediction.

**Cleaning and scaling**

This notebook read the already cleaned and joined Parquet data. It did not overwrite that dataset. The source pipeline filtered fares, passenger counts, and coordinates, matched taxi pickup hours to weather hours, and removed fares above $500. Input features use different units. If a future model needs scaling, we will fit the scaler on training data only.

**Databricks execution DAG**

![Muhammad Spark execution DAG](https://github.com/Muhkhan408/CS483-project/blob/asjadKhan/muhammad_dag.jpg)

This graph shows Spark processing roughly 54 million records and grouping fares by wet and dry weather, using parallel aggregation and shuffle operations.

**Main takeaway**

Our combined dataset passed the final checks shown in this notebook. Weather has a small observed relationship with the average fare, but further modeling is needed before drawing conclusions.

**GitHub work**

This work belongs in our team's [GitHub repository](https://github.com/Muhkhan408/CS483-project/tree/main). After my notebook and report are pushed on my own branch, I will add the real branch and PR links here.

- My branch: [add actual link]
- My reviewed pull request: [add actual link]
