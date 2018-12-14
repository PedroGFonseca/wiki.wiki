## Summary: 
* BigQuery: No ops data warehousing and analytics 
* Cloud dataflow: No ops data pipelines  
  * Can either be batch or streaming 

# BigQuery 
- Query large datasets in seconds 
- Cluster free 
- You can ingest json into bigQuery (not as efficient) 
- Good for ad-hoc analysis, but not for real time stuff 
- The database also becomes shareable for other people 
- In BigQuery the data is *columnar*, not done in rows. In fact the column are separate files. You are charged per column. 
-  BigQuery is mostly designed for immutable, very large datasets.
- Probably 

## Writing functions in BigQuery 
- It may be a good idea prototype in the web interface 
- Turn off the legacy SQL if you are only using normal SQL
- The Validate button will tell you how much data you will be using (ergo paying for)
- You can then export to Google Sheets, which can also be very cool
- the FROM is always project_name.dataset_name.table_name, if you forget project it will go to the current one
- you can, of course, use this from python, and get stuff back in pandas 

## Selecting date range: 
```
SELECT ... 
... 
FROM
    TABLE_RATE_RANGE(my_project:applogs.events_, 
    TIMESTAMP('2012-05-01'), 
    TIMESTAMP('2012-05-03'),
) 
```

To see some samples, look at the dataset and search for: 
- bigquery-samples

## An example architecture for data analytics 
![](https://i.imgur.com/lAyWDOS.png)

## Project, dataset, table, job 
![](https://i.imgur.com/e39zWpY.png)
- The project has the billing, collaborators, etc 
- A view of the dataset can also be shared 
- Dataset is a collection of tables 
- Tables are collections of columns 
- Jobs are potentially long-running action (and can be cancelled) 

## Example crazy ass query

```
SELECT
  airline,
  num_delayed,
  total_flights,
  num_delayed / total_flights AS frac_delayed
FROM (
SELECT
  f.airline AS airline,
  SUM(IF(f.arrival_delay > 0, 1, 0)) AS num_delayed,
  COUNT(f.arrival_delay) AS total_flights
FROM
  `bigquery-samples.airline_ontime_data.flights` AS f
JOIN (
  SELECT
    CONCAT(CAST(year AS STRING), '-', LPAD(CAST(month AS STRING),2,'0'), '-', LPAD(CAST(day AS STRING),2,'0')) AS rainyday
  FROM
    `bigquery-samples.weather_geo.gsod`
  WHERE
    station_number = 725030
    AND total_precipitation > 0) AS w
ON
  w.rainyday = f.date
WHERE f.arrival_airport = 'LGA'
GROUP BY f.airline
  )
ORDER BY
  frac_delayed ASC
```