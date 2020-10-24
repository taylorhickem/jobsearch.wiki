## module description
This module performs operations on the sql database _jobs.db_ and updates the google spreadsheet aka _gsheet_ (functions not shown here)

## associated file(s)
jobs.db

## imported modules
```
   from sqlalchemy import create_engine
   import pandas as pd
   import agent
   import sqlite3
```
## static variables
* engine : an sqlAlchemy database engine for jobs.db)
* sources : a dictionary of sources with 2 fields {'name:, 'url'}

## methods
* load()
* setup()
* get_jobs()
* add_jobs()
* get_sources()

### load()
loads the sqlite engine from file by calling _create_engine_
```
   engine = create_engine(SQL_DB_NAME, echo=False)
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

### get_jobs()
returns the job table
```
    jobs = pd.read_sql_table('job',con=engine)
```

### add_jobs()
input is a pandas dataframe of job records. Takes job records and updates the database.
takes optional parameter _append_ (True/False) to either replace or append new records
```
    if append:
        ifex = 'append'
    else:
        ifex = 'replace'
    jobs.to_sql('job', con=engine, if_exists=ifex, index=False)
```

### get_sources()
returns the source table
```
   s = pd.read_sql_table('source',con=engine)
```

