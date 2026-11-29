**FareWise — NYC Taxi Zones GeoJSON EDA**

**Student:** Pawan  
**Dataset:** NYC Taxi Zones, GeoJSON  
**Tool:** PySpark in Databricks Serverless
**Repository:** [CS483-project](https://github.com/Muhkhan408/CS483-project/tree/main)

**What I did**

I loaded the GeoJSON file using Spark and separated its `features` array into rows. I explored zone IDs, borough names, area, boundary length, and geographic shapes. This dataset adds a different data format to our project because it contains nested geographic coordinates.

**Main results**

- The file contains **263 geographic features** and **260 unique location IDs**.
- All **263 features** have `MultiPolygon` geometry.
- No missing values were found in the selected ID, name, borough, area, length, geometry, or coordinate fields.
- The borough counts were **69 Manhattan, 69 Queens, 61 Brooklyn, 43 Bronx, 20 Staten Island, and 1 EWR**.
- The median source shape area was about **0.0002683** and median shape length was about **0.08434**. These are source geometry values, not automatically miles or square miles.

**Taxi zones by borough**

![Taxi zones by borough](https://github.com/Muhkhan408/CS483-project/blob/pawanKumar/taxi_zones_borough.png)

**How complicated are the geographic shapes?**

![Number of polygon parts](https://github.com/Muhkhan408/CS483-project/blob/pawanKumar/taxi_zones_polygon_parts.png)

Most features contain one polygon part, but the largest has **33 parts**.

**Outliers and repeated IDs**

The IQR check identified **15 unusually large features** by area and **9 unusual features** by boundary length. Jamaica Bay was the largest area in the results. Large regions are not automatically wrong, so we kept them.

Two location IDs appeared more than once:

- ID **103** appeared **three times** for Governor's Island/Ellis Island/Liberty Island.
- ID **56** appeared **twice** for Corona.

The records share the same names but have different areas. They appear to represent different geographic pieces of the same named zones, so we kept them. We did not assume the repeated IDs were accidental duplicates.

**Cleaning and scaling**

I checked for missing or empty names, valid numeric IDs, valid polygon types, and positive area and length. **All 263 geographic features passed** these basic checks. I also checked the scales of shape area and length. We do not need scaling for our planned map and geographic exploration. If these measurements become machine learning features, we can reconsider scaling.

**Databricks execution DAG**

![Pawan Spark execution DAG](https://github.com/Muhkhan408/CS483-project/blob/pawanKumar/pawan_dag.jpg)

This graph shows Spark working with the GeoJSON features and joining them to the list of repeated IDs to inspect those records.

**Main takeaway**

The GeoJSON data gives our project useful geographic information and a semi-structured format. We have explored the zones, but we have **not yet matched them to all taxi trips**.

**GitHub work**

This work belongs in our team's [GitHub repository](https://github.com/Muhkhan408/CS483-project/tree/main). After my notebook and report are pushed on my own branch, I will add the real branch and PR links here.

- My branch: [add actual link]
- My reviewed pull request: [add actual link]
