**FareWise — Historical Weather EDA**

**Student:** Joshua  
**Dataset:** Historical hourly NYC weather from Open-Meteo, CSV  
**Tool:** PySpark in Databricks Serverless
**Repository:** [CS483-project](https://github.com/Muhkhan408/CS483-project/tree/main)

**What I did**

I loaded the weather CSV in Spark and explored temperature, precipitation, snowfall, and wind speed. I checked missing values, duplicate hours, data types, unexpected negative readings, and outliers. I also plotted temperature and compared wet and dry hours.

**Main results**

- Total records: **56,928 hourly observations** from **January 1, 2009 to June 30, 2015**.
- Average temperature: **12.18°C**. Median temperature: **12.6°C**.
- Lowest temperature: **-19.1°C**. Highest: **39.2°C**.
- Average precipitation: about **0.13 mm per hour**. Average wind speed: **11.39 km/h**.
- **49,232 dry hours** and **7,696 wet hours** using precipitation above zero.

**Temperature distribution**

![Hourly temperature distribution](assets/weather_temperature.png)

The graph shows that temperature changes across the year. Spark grouped temperatures into ranges before the results were plotted.

**Data checks and outliers**

We found **no missing fields, repeated timestamps, or invalid numeric types** in the checks we ran. We also found **zero negative precipitation, snowfall, or wind-speed values**.

Using the IQR method, we found:

- **0** temperature outliers.
- **1,481** wind-speed outliers.
- **7,696** precipitation outliers.

For precipitation, the first and third quartiles were both zero. Because of that, the IQR method flagged every wet hour. Rain and high wind can be real, so we decided to keep them.

**Cleaning and scaling**

After checking timestamps, missing values, and nonnegative weather measurements, **all 56,928 rows remained**. No cleaning removals were needed. Weather features have different units, so some future machine learning models may need scaling. We will only fit scalers on training data.

**Databricks execution DAG**

![Joshua Spark execution DAG](assets/joshua_dag.jpg)

This graph shows Spark scanning weather data, filtering, grouping by time, and moving grouped data through a shuffle.

**Main takeaway**

The hourly weather data was complete in the checks we ran. We should keep real weather extremes instead of removing them simply because they are unusual.

**GitHub work**

This work belongs in our team's [GitHub repository](https://github.com/Muhkhan408/CS483-project/tree/main). After my notebook and report are pushed on my own branch, I will add the real branch and PR links here.

- My branch: [add actual link]
- My reviewed pull request: [add actual link]
