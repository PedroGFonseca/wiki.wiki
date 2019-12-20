Most common pattern: 
> Year-Month-Day Hour:Minute:Second  
> `%Y-%m-%dT%H:%M:%S`

Extracting a timestamp from a string
```
from datetime import datetime 
date = '2020-01-19'
datetime.strptime(date, '%Y-%m-%d')
```

Extracting string from a timestamp: 
> `my_timestamp.strftime()`

Extracting time based info with Pandas
```
new = pd.DataFrame()
new['date'] = time_as_a_timestamp
new['day'] = new['date'].dt.day
new['month'] = new['date'].dt.month
new['year'] = new['date'].dt.year
new['hour'] = new['date'].dt.hour
new['minute'] = new['date'].dt.minute
new['second'] = new['date'].dt.second
new['day of the week'] = new['date'].dt.weekday
new['day of the week name'] = new['date'].dt.weekday_name
new['quarter'] = new['date'].dt.quarter
new['is it a leap year?'] = new['date'].dt.is_leap_year

```

Tranasforming to timestamp 
> `dev_time = inferred_dates.astype(int)`

