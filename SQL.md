## dealing with sql dumps 
Note: this is assuming you are using ubuntu

### Installs
```
sudo apt-get install mysql-server
# give it a password (or don’t)  
# if you leave it empty then don't use the `-p` flag in the other points here
sudo apt-get install libmysqlclient-dev
```

### setting up database 
```
mysql -u root -p -e "CREATE DATABASE tempdb"
```

#### this runs the script that's in the dump into tempdb 
```
mysql -u root -p tempdb < path_to_file
```

### Python installs 
```
pip3 install mysqlclient 
pip3 install sqlalchemy 
```

### Python part
```
import pandas as pd 
from sqlalchemy import create_engine

# remember to put your password here 
engine = create_engine('mysql://root:<whatever_your_password_is>@localhost/tempdb')  

tables = {table: pd.read_sql_query(
         'SELECT * from ' + table, engine) 
         for table  in engine.table_names()}

# tables is now a dictionary that you turn into a pandas DataFrame! 
# Note that you may need to select a particular key of the dict (they are tables)
```

### common errors 

if "table" does not exist 
```
# this is all on the terminal 

# Open the thing: 
mysql -u root -p tempdb

# Create the table 
CREATE TABLE <table_name> <col names and types> 

# test that it works 
DESCRIBE <table_name>
```

This is an example of creating a table: 

```
CREATE TABLE my_awesome_table (
    clientname VARCHAR(255),   # <--- string 
    clienturl VARCHAR(255),
    numberofvisits INT(64),
    date DATE);
```