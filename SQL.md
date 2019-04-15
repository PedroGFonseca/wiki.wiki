# SQL

### Definitions 
A relational database is a database that organizes information into one or more tables.  
A table is a collection of data organized into rows and columns (tables are sometimes referred to as relations.)

### data types 
All data stored in a relational database is of a certain data type. Some of the most common data types are: 
* INTEGER, a positive or negative whole number
* TEXT, a text string
* DATE, the date formatted as YYYY-MM-DD for the year, month, and day
* REAL, a decimal value 

### creating a table
```
CREATE TABLE table_name (
    column_1 data_type, 
    column_2 data_type,
    column_3 data_type
);
```

### adding entries 
```
INSERT INTO celebs (id, name, age) 
VALUES (1, 'Justin Bieber', 22);
```

### selecting all data in column 
```
SELECT name FROM celebs;
```

### adding a column 
```
ALTER TABLE celebs 
ADD COLUMN twitter_handle TEXT;
```

### Updating a table
```
UPDATE celebs 
SET twitter_handle = '@taylorswift13' 
WHERE id = 4;  # if categorical, you need quotes, or it will assume you want a column
```

### deleting a table 
```
DELETE FROM celebs 
WHERE twitter_handle IS NULL
```

### Constraints 
Constraints that add information about how a column can be used are invoked after specifying the data type for a column. They can be used to tell the database to reject inserted data that does not adhere to a certain restriction. 
Example: 
```
CREATE TABLE celebs (
   id INTEGER PRIMARY KEY, 
   name TEXT UNIQUE,
   date_of_birth TEXT NOT NULL,
   date_of_death TEXT DEFAULT 'Not Applicable'
);
```

### Selecting 
```
SELECT column1, column2 
FROM table_name;
```

### aliaseseses
```
SELECT name AS 'Titles'
FROM movies;
```

### Distinct

DISTINCT is used to return unique values in the output. It filters out all duplicate values in the specified column(s).
```
SELECT DISTINCT tools 
FROM inventory;
```

### WHERE
```
SELECT *
FROM movies
WHERE imdb_rating > 8;
```

### LIKE
```
SELECT * 
FROM movies
WHERE name LIKE 'Se_en';  
```
LIKE is not case sensitive!   

`_` is one missing character.  
`Se_en` # <--- Seven, Se7en, etc   

`%` is zero or more missing characters   
`a%` is a, apple, ardvaark, achtung...   
`%man%` is kind of "contains man"   

### missing values 
You can use the commands `IS NULL`, `IS NOT NULL`

### BETWEEN
```
SELECT *
FROM movies
WHERE name BETWEEN 'A' AND 'J';

SELECT *
FROM movies
WHERE year BETWEEN 1990 AND 1999;
```

- BETWEEN two letters **is not** inclusive of the 2nd letter.
- BETWEEN two numbers **is** inclusive of the 2nd number.

### AND 
```
SELECT * 
FROM movies
WHERE year BETWEEN 1990 AND 1999
   AND genre = 'romance';
```

### OR 
```
SELECT *
FROM movies
WHERE year > 2014
   OR genre = 'action';
```

### ORDER 
```
SELECT *
FROM movies
WHERE imdb_rating > 8
ORDER BY year DESC;
```
_Note: ORDER BY always goes after WHERE (if WHERE is present)_

### LIMIT
Number of rows to display 
```
SELECT *
FROM movies
LIMIT 10;
```
Notes: 
- always goes at the end 
- not supported in all SQL databases

### CASE
SQL Equivalent to if-then 
```
SELECT name,
 CASE
  WHEN imdb_rating > 8 THEN 'Fantastic'
  WHEN imdb_rating > 6 THEN 'Poorly Received'
  ELSE 'Avoid at All Costs'
 END AS 'Review'     # <---- this AS 'review' is optional, but makes it more readable
FROM movies;
```

### COUNT 
```
SELECT COUNT(*)
FROM table_name;
```

### SUM, MIN, MAX, AVG 
```
SELECT MAX(downloads)
FROM fake_apps;
```

### ROUND 
```
SELECT ROUND(price, 0)
FROM fake_apps;
```

### GROUP BY 
```
SELECT year,
   AVG(imdb_rating)
FROM movies
GROUP BY year
ORDER BY year;
```

Note: looks like the group by part needs to be at the end 

Group by a calculation on a column: 
```
SELECT ROUND(imdb_rating),
   COUNT(name)
FROM movies
GROUP BY 1
ORDER BY 1;
```
Note: Here, the 1 refers to the first column in our `SELECT` statement, `ROUND(imdb_rating)`.

### HAVING 
A bit like `WHERE`, but for aggregations. `WHERE` would have operated at the line level. `HAVING` operates at the groups level.

From stackoverflow: _"As a rule of thumb, use WHERE before GROUP BY and HAVING after GROUP BY. It is a rather primitive rule, but it is useful in more than 90% of the cases."_

```
SELECT year,
   genre,
   COUNT(name)
FROM movies
GROUP BY 1, 2
HAVING COUNT(name) > 10;
```
**Important:** `HAVING` statement always comes after `GROUP BY`, but before `ORDER BY` and `LIMIT`.

### Tables
<img src="https://i.imgur.com/8kLL7wN.png" width="450">

### Combining tables 
```
SELECT *
FROM orders
JOIN customers
  ON orders.customer_id = customers.customer_id;
```

Another example: 
```
SELECT orders.order_id,
   customers.customer_name
FROM orders
JOIN customers
  ON orders.customer_id = customers.customer_id;
```
Notice the disambiguation of the column names. 

### Primary and foreign keys 
Primary keys have a few requirements:
- None of the values can be NULL.
- Each value must be unique 
- A table can not have more than one primary key column.

When the primary key for one table appears in a different table, it is called a foreign key. 

### Cross join 

Join all combinations 
```
SELECT shirts.shirt_color,
   pants.pants_color
FROM shirts
CROSS JOIN pants;
```

A common usage of CROSS JOIN is when we need to compare each row of a table to a list of values.
(e.g. if you need to repeat the row 12 times, once for each month. Bit weird so far.)

### UNION 
Stacks one dataset on top of another

```
SELECT *
FROM table1
UNION
SELECT *
FROM table2;
```

Rules: 
- Tables must have the same number of columns.
- The columns must have the same data types in the same order as the first table.

### WITH 
Useful when one query requires a previous one. Looks like a way to preserve state for a bit by making a temporary table.  

```
WITH previous_results AS (     # <---- here, previous results becomes an alias 
   SELECT ...
   ...
   ...
   ...
)
SELECT *
FROM previous_results
JOIN customers
  ON _____ = _____;
```

### EXTRACT 
The EXTRACT() function extracts a part from a given date.
```
# Extract the year and month from a datetime:
SELECT EXTRACT(YEAR_MONTH FROM "2017-06-15 09:34:21");
```