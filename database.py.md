## module description
This module performs operations on the sql database _jobs.db_, access to the config json files and updates the google spreadsheet aka _gsheet_ 

## associated file(s)
* jobs.db sqlite database
* [config](https://github.com/taylorhickem/jobsearch/wiki/config) files

## external dependencies
```
import json
import pandas as pd
from sqlalchemy import create_engine
from sqlalchemy.engine.reflection import Inspector
import gsheet.api as gs #private module wrapper for Google Spreadsheet API
```
## imported modules from this package
1. agent.py
```
import agent
```
## module variables
* engine : an sqlAlchemy database engine for jobs.db
* gs_engine : a __SheetsEngine__ object from a private python module _gsheet.api_ that is a wrapper for Google sheets API
* inspector : sqlAlchemy __Inspector__ for getting database schema information
* sources : a dictionary of sources with 2 fields {'name:, 'url'}
* SQL_DB_NAME : str name of the sqlite database 'sqlite:///jobs.db'
* table_names : list [] of names of tables available in the sqlite database
* NUMERIC_TYPES : list [] defining numeric data types ['int','float']
* [config](https://github.com/taylorhickem/jobsearch/wiki/config) dictionaries : CONFIG_FILES, GSHEET_CONFIG

## .load()
Loads the sqlite engine, gsheet engine and config files using [load_config_files()](https://github.com/taylorhickem/jobsearch/wiki/config#load_config_files)

```
def load(loadsheet=True):
    global engine, SQL_DB_NAME, table_names
    load_config_files()
    ...
```
checks if engine already exists before calling _create_engine_
```
    if engine is None:
        engine = create_engine(SQL_DB_NAME, echo=False)
        load_inspector()
    ...
```
loads the gsheet engine [.load_gsheet()](https://github.com/taylorhickem/jobsearch/wiki/database.py/#load_gsheet) and re-runs [.update_config()](https://github.com/taylorhickem/jobsearch/wiki/config#update_config) to sync the json config files
```
    ...
    if loadsheet:
        load_gsheet()
        update_config()
```
### .load_gsheet()
creates an instance of the the class __SheetsEngine__ from the API wrapper module _gsheet.api_
```
def load_gsheet():
    global gs_engine
    if gs_engine is None:
        gs_engine = gs.SheetsEngine()
```
### .load_inspector()
creates an instance of sqlAlchemy class __Inspector__ and uses it to set the names of the tables in the sqlite database to variable _table_names_
```
def load_inspector():
    global inspector, table_names
    inspector = Inspector.from_engine(engine)
    table_names = inspector.get_table_names()
```

### setup()
initializes the database for first time setup
adds the sources from the dictionary and adds jobs from csv file
```
    # add sources
    s = pd.DataFrame(sources)
    s.to_sql('source', con=engine, if_exists='replace', index=False)
    # add jobs
    jobs = pd.read_csv(agent.files['job_openings'])
    add_jobs(jobs,append=False)
```

## methods
1. [.get_table()](https://github.com/taylorhickem/jobsearch/wiki/database.py/#get_table)       gets an sql table as a pandas __DataFrame__
2. [.update_table()](https://github.com/taylorhickem/jobsearch/wiki/database.py/#update_table)    writes a pandas __DataFrame__ object to an sql table
3. [.table_exists()](https://github.com/taylorhickem/jobsearch/wiki/database.py/#table_exists)    checks if an sql table exists
4. [.get_sheet()](https://github.com/taylorhickem/jobsearch/wiki/database.py/#get_sheet)       gets a range from the gsheet as a pandas __DataFrame__
5. [.post_to_gsheet()](https://github.com/taylorhickem/jobsearch/wiki/.post_jobs_to_gsheet()#post_to_gsheet)  writes a pandas __DataFrame__ object to a range in the gsheet
6. [.get_jobs()](https://github.com/taylorhickem/jobsearch/wiki/database.py/#get_jobs)        gets the table of jobs as a pandas __DataFrame__
7. [.update_match()](https://github.com/taylorhickem/jobsearch/wiki/database.py/#update_match) updates the table 'match' with new matches by updating the record field values in-place without row replacement

### .get_table()
gets an sql table as a pandas __DataFrame__ from input _tableName_. checks if the table exists using [.table_exists()](https://github.com/taylorhickem/jobsearch/wiki/database.py/#table_exists) and if so then gets the table using pandas method _read_sql_table()_, otherwise returns a null

```
def get_table(tableName):
    if table_exists(tableName):
        tbl = pd.read_sql_table(tableName,con=engine)
    else:
        tbl = None
    return tbl
```

### .update_table()
writes a pandas __DataFrame__ object _tbl_ to an sql table using the pandas method _.to_sql()_. Optional parameter _append_ provides option of force overwrite or update with new records.

```
def update_table(tbl,tblname,append=True):
    global engine
    if append:
        ifex = 'append'
    else:
        ifex = 'replace'
    tbl.to_sql(tblname, con=engine, if_exists=ifex, index=False)
```
### .table_exists()
checks if the table _tableName_ is in the list _table_names_. If _inspector_ is not already loaded then it loads it.

```
def table_exists(tableName):
    global inspector, table_names
    load_inspector()
    return tableName in table_names
```

### .get_sheet()
Gets a range with id _rnge_code_ from the gsheet as a pandas __DataFrame__ using __SheetsEngine__ method _.get_rangevalues()_.

uses local [GSHEET_CONFIG](https://github.com/taylorhickem/jobsearch/wiki/config#gsheet_configjson) dictionary to get the _wkbid_ and _rng_config_ data from the _range_code_.
```
    ...
    wkbid = GSHEET_CONFIG['wkbid']
    rng_config = GSHEET_CONFIG[rng_code]
    rngid = rng_config['data']; hdrid = rng_config['header']
```
uses __SheetsEngine__ method _.get_rangevalues()_ to get _valueList_ as a 2D string array and _header_ as a 1D array on the 1st row to define the column names. Then creates a pandas __DataFrame__ from _valueList_ and _header_.
```
def get_sheet(rng_code):
    ...
    valueList = gs_engine.get_rangevalues(wkbid,rngid)
    header = gs_engine.get_rangevalues(wkbid,hdrid)[0]
    rng = pd.DataFrame(valueList, columns=header)
    ...
    return rng
```
converts types using the optional _data_types_ {} dictionary in the table config dictionary.  Each entry in the dictionary has the name of the field _field_ and _typeId_ the name of the data type (ex 'int', 'float'). Where the data type is numeric, it is first converted using pandas _.to_numeric()_ in order to avoid an error if there is a comma. 
```
   ...
    if 'data_types' in rng_config:
        data_types = rng_config['data_types']
        for field in data_types:
            typeId = data_types[field]
            if not typeId in ['str','date']:
                if typeId in NUMERIC_TYPES:
                    #to deal with conversion from '' to nan
                    rng[field] = pd.to_numeric(rng[field]).astype(typeId)
                else:
                    rng[field] = rng[field].astype(typeId)
    return rng
```

### .get_jobs()
returns the job table
```
    jobs = pd.read_sql_table('job',con=engine)
```

### .update_match()
updates the table 'match' with new matches by updating the record field values in-place without row replacement. Performs the operations using pandas __DataFrame__ methods rather than the SQL database.

inputs to the method are the new matches _new_matches_ and the existing match table _match_. 
```
def update_match(new_matches,update=True):
    ...
    match = get_table('match')
    ...
```
both _new_matches_ and _match_ are set with the same index _jobid_
```
    ...
        new_matches.set_index('jobid',inplace=True)
        match.set_index('jobid',inplace=True)
    ...
```
the records are updated using _.update()_. The method is  more selective than replacing the entire row by using _.append()_ or a sql statement using 'REPLACE'.  the _.update()_ method selectively updates certain fields from the _new_matches_ while preserving values in other fields in _match_ that are not affected by _new_matches_.
```
    ...
        match.update(new_matches)
    ...
```
once finished the jobid is added back as a field using _.reset_index()_
```
    ...
        match.reset_index(inplace=True)
    ...
```
the updated __DataFrame__ is pushed as replacement to the sqlite database
```
    ...
    match.to_sql('match', con=engine, if_exists='replace', index=False)
```


