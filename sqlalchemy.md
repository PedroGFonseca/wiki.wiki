# sqlalchemy

## Context 
### Based on 
- [medium tutorial](https://medium.com/hacking-datascience/sqlalchemy-python-tutorial-abcc2ec77b57)
- [SO answer about creating new DB](https://stackoverflow.com/questions/6506578/how-to-create-a-new-database-using-sqlalchemy)
- [ORM tutorial](https://docs.sqlalchemy.org/en/latest/orm/tutorial.html)

### Use cases: 
1. Local Mysql database 
2. Google cloud sql (one answer [here](https://stackoverflow.com/questions/10763171/can-sqlalchemy-be-used-with-google-cloud-sql) looks promising)

### Our example: 
Our example will have the following tables: 

`student` table:
- id (int) --> primary key 
- name (string)
- age (int) 
- height (float) 
- vegetarian (Bool) 
- school (foreign key)

`school` table: 
- id (int) --> primary key 
- name (string)
- year_built (int)

# Mysql

### Setup 
```
% reset -f 
!rm test.sqlite
from sqlalchemy import create_engine, Table, MetaData, Column, Integer, ForeignKey, String, Boolean, Float
from sqlalchemy_utils import database_exists, create_database
from sqlalchemy.ext.declarative import declarative_base
import pandas as pd
```

### Creating or connecting to a database
Check if the database exists, and if it does not, create it

```
db_location = "sqlite:///test.sqlite"
engine = create_engine(db_location)

if not database_exists(engine.url):
    create_database(engine.url)

print(database_exists(engine.url))

connection = engine.connect()
```  

### Declaring a mapping and creating the Tables
You can think of these as the base for our "records"

```
Base = declarative_base()

class School(Base):
    __tablename__ = 'schools'
    
    school_id = Column(Integer, primary_key=True)
    name = Column(String(16), nullable=False)
    year_built = Column(Integer, nullable=True)


class Student(Base):
    __tablename__ = 'students'
    
    student_id = Column(Integer, primary_key=True)  
    name = Column(String, nullable=True)  # <--- weirdly, the word "name" will become the column name 
    age = Column(Integer, nullable=True)
    height = Column(Float, nullable=True)
    is_vegetarian = Column(Boolean, nullable=True)
    school = Column(ForeignKey('schools.school_id'), nullable=True)  # <-- notice the reference to another table
```

Note: this gives some cryptic errors when it goes wrong. 

A few reasons for failing may be:
1. The primary key isn't an int (I think)
2. The type isn't supported 
3. Trailing commas from some copy paste


Now that we've got students and schools, let's make some tables.
```
Base.metadata.create_all(engine)
```

### Creating an instance of a mapped class 

```
my_school = School(
    name='St Mark',
    year_built = 1984,
)
```
We didn't pass an id_, but that will be handled by sqlalchemy. 

### Sessions 
The ORM’s “handle” to the database is the Session. We will now setup a session, and bind it to our engine. 

```
from sqlalchemy.orm import sessionmaker
Session = sessionmaker(bind=engine)
```
Now we will actually instanciate the session itself: 
```
session = Session()
```
Add our school to the session (not to the database just yet) 
```
session.add(my_school)
```
We can of course add multiple objects in one go: 

```
session.add_all([
    School(name='St Rupert', year_built=1946),
    School(name='Nursing school'),
])

session.add_all([
    Student(name='Frank', age=12, height=1.65, is_vegetarian=False, school=1),
    Student(name='Hannah', age=11, height=1.55, is_vegetarian=True, school=3),
])

```
We will now actually change the database, by commiting, which will cause an INSERT statement. 
```
session.commit()
```

### Reading the existing info 
```
query = "SELECT * FROM Schools"
pd.read_sql(query, engine.connect())

query = """ 
SELECT *
FROM students
JOIN schools 
on students.school = schools.school_id
"""
pd.read_sql(query, engine.connect())
```

### Writing more data in from Pandas 

```
some_schools = pd.DataFrame([{'name':'St Francis', 'year_built':1925},
                {'name':'Sta Marta', 'year_built':1905}])

some_schools.to_sql(name='schools', con=connection, if_exists='append', index=False)
```
