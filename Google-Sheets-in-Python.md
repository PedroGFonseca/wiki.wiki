# gpsread

## Setup
```
from google.colab import drive
import pandas as pd
from google.colab import auth
from google.auth import default
import gspread

auth.authenticate_user()
```

# reading

```
def get_sheet(sheet_name):

  # 1. Authorizing google colab
  auth.authenticate_user()

  # 2. credentials for google sheets
  creds, _ = default()

  # 3. authotizing the connection
  gc = gspread.authorize(creds)

  #4. Connecting
  worksheet = gc.open(sheet_name).sheet1

  #5. Exporting data to get_all_values gives a list of rows.
  rows = worksheet.get_all_values()

  # 6. Using pandas to convert to a DataFrame and render.
  df = pd.DataFrame.from_records(rows)

  # 7 make the first row the columns 
  df.columns = df.iloc[0]
  df = df.drop(0)

  return df
```

## Writing 

```
def write(df, name):
  # 1. Authorizing google colab
  auth.authenticate_user()

  # 2. credentials for google sheets
  creds, _ = default()

  # 3. authotizing the connection
  gc = gspread.authorize(creds)

  #4 and 5. Open our new sheet and add some data. If it does not exist, create it 
  try: 
    worksheet = gc.open(name).sheet1
    print('Warning, spreadsheet exists, may cause overwrite') 

  except: 
    print('creating new spreadsheet')
    sh = gc.create(name)
    worksheet = gc.open(name).sheet1

  #6 reset index to avoid losing them in the values conversion
  to_write = df.reset_index()

  #7 now the hacky bit. Get the columns into a dataframe
  columns = pd.DataFrame(to_write.columns)

  #8 reset the col names (this is the 0, 1, 2... that will be ignored in the write)
  to_write.columns = range(to_write.columns.size)

  #9 now transpose, contacatenate, and transpose again (lol)
  to_write = pd.concat([columns, to_write.T], axis=1).T

  #10 write, while doing an appropriate fillna (in this case empty string)
  worksheet.update('A1', to_write.fillna('').values.tolist())
```

# Alternative - Pygsheets (Google Sheets Python API)
## Installing 
`pip3 install pygsheets`

## Authenticating 
### The first time (setting up) 
This is a bit of work the first time, but should be easy from then on: 
1. Go to [Google developers console](https://console.developers.google.com/)
2. Create a project (e.g. _my-pyggy-project_)
3. Go to dashboard on the left side menu, and click "enable APIs and services"
4. Find Sheets, and click "enable this API"
5. Find Drive, and click "enable this API" (it won't work without this step!)
5. Click "Credentials" on the left side panel  
6. Go to OAuth consent form and fill in the compulsory fields. Click save.
7. On the line of your new credential, click the Download (down arrow, on the far right)
8. Call your file `client_secret.json` and place it next to the script 
- Alternatively you can parametrize a location 

## Basic usage

Authorising:  
`gc = pygsheets.authorize()`

Creating a new sheet   
`sh = gc.create('test1')`

Opening an existing spreadsheet   
`sh = gc.open('test1')`

Selecting an existing worksheet ("tab")  
`wks = sh.sheet1`

Update a cell with value  
`wks.update_value('A1', "something cool")`

Updating a cell with formatting   
`wks.cell('B1').set_text_format('bold', True).value = 'heights'`

Creating a row   
`wks.update_values('A2:A5',[['name1'],['name2'],['name3'],['name4']])`

Creating a column   
```
heights = wks.range('B2:B5', returnas='range')  # get the range as DataRange object
heights.name = "some_heights"  # name the range
heights.update_values([[50],[60],[67],[66]]) # update the values

Note: you can't use this name again, unless you do this: 
# wks.delete_named_range("some_heights")
```

Using a previously named range to perform some logic   
`wks.update_value('B6','=average(some_heights)')`

Adding a numpy array   
```
my_nparray = np.random.randint(10, size=(2, 2))
# update the sheet with array
wks.update_values('A7', my_nparray.tolist())
```

Share with an email    
`sh.share(<email address>)`

Getting data into a pandas dataframe   
```
df = wks.get_as_df()

# this brings a lot of empty rows and cols however, so we'll use this instead: 
def get_sheet_into_pandas(sheet):
    sheet_df = sheet.get_as_df(empty_value=np.nan)
    return sheet_df.dropna(how='all', axis=1).dropna(how='all', axis=0)
    
df = get_sheet_into_pandas(wks)  
# the np.nan and dropna ensures we only keep the bits we need 
```

Append to the dataframe, and overwrite the sheet     
```
new_row = pd.Series({'names': 'John', 'heights': 75}, name='does not matter')
df = df.append(new_row)

wks.set_dataframe(df, start='A1')
```