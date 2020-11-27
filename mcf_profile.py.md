## module description
This module extracts information from a job profile such as structured fields : years of experience, closing date, as well as unstructured information such as keywords from the description. The module uses the sqlite table 'profile' to store the results.

## using the module
### from cmd line
update the 20 most recent job profiles and store to the sqlite db

```
\jobsearch>python report.py update_job_profiles 20
```

### from python environment
update the 40 most recent job profiles and store to the sqlite db

```
>>>import mcf_profile as prf
>>>prf.load()
>>>prf.update_job_profiles(40)
```
get the url for the first record in 'job' sqlite table
```
>>>import database as db
>>>db.load()
>>>jobs = db.get_jobs()
>>>job = jobs.iloc[0]
>>>url = prf.profile_url(job.urlid)
```

shutdown webdriver before exiting (restart console, finished using the module)

```
>>>prf.jobsite.driver.quit()
>>>quit()
```
## sqlite db tables used
* profile : table of job profile records. 

### profile
key = jobid, contains 6 fields, 5 structured and 1 unstructured
* jobid : (key) same used in 'job' table
* url : string url to the profile page
* mcf_ref : key specific for the MyCareerFutures website
* closing_date : datetime.date 
* years_experience : expected years of experience, can be blank
* applicants : number of applications received
* industry_classification : string shorthand code for the industry type
* description : human readable text in the role description section under "Roles and Responsibilities"

## external dependencies
```
import time
import datetime as dt
import pandas as pd
import bs4
```

## imported modules from this package
1. agent.py
2. [database.py](https://github.com/taylorhickem/jobsearch/wiki/database.py)

```
from agent import JobSearchWebsite
import database as db
```


## module variables
* jobsite : a __JobSearchWebsite__ object
* profiles : pandas __DataFrame__ local copy of the sqlite table 'profile' which contains the profile records
* mainURL : string for the root url of the MyCareerFutures website

## methods
* load()
* profile_url()
* update_job_profiles()
* get_profileRecord()
* update_db()

## load()
create instance of _jobsite_ (if it doesn't already exist) and pulls _mainURL_ from _jobsite_
```
def load(db_only=False):
    ...
    jobsite = JobSearchWebsite()
    mainURL = jobsite.mainURL
    ...
```
fetches the 'profile' records from the sqlite db and stores into local variable _profiles_
```
    ...
    if db.table_exists('profile'):
        profiles = db.get_table('profile')
```

## profile_url()
creates a url string by combining the main root url with the profile specific urlid 
and appending the 'job/' url string
```
def profile_url(urlid,mainURL=None):
    ...
    url = mainURL + 'job/' + urlid
```

## update_job_profiles()

process overview

![process overview](https://github.com/taylorhickem/jobsearch/blob/firstbranch/documentation/update_job_profile_process_flow.PNG)

gets the list of jobids which don't yet have a corresponding profile and queries the job profile pages, then for each jobid calls [get_profileRecord()](https://github.com/taylorhickem/jobsearch/wiki/.get_profileRecord()) to extract the 5 structured fields and the description section. At the end stores the results into sqlite table 'profile'. Includes an exception handler for each profile query (rather than perform the operation in bulk using list comprehension, etc..).

```
def update_job_profiles(limit=200):
    profileRcds= []
    idList = get_profile_ids().values.tolist()
    ...
    for prfid in idList:
    ... (includes an exception handler)
            rcd = get_profileRecord(prfid[1], prfid[0], mainURL)
    ...
    profiles = pd.DataFrame.from_records(profileRcds)
```

Store the results into sqlite table 'profile'

```
    ...
    update_db(profiles)
```

## get_profileRecord()
creates a profile record as {} dictionary from a _jobid_ and _urlid_ by extracting the 5 structured fields and the description section from the html page. Uses package _bs4_ BeautifulSoup to navigate the nested tree of the html source code using BeautifulSoup __Tag__ objects. The fields are extracted one-by-one using built-in string methods to parse the contents from the __Tag__ elements. For details see [get_profileRecord()](https://github.com/taylorhickem/jobsearch/wiki/.get_profilerecord())

## update_db()
updates the sqlite table 'profile' from the local copy _profiles_. Performs the database operations to compare rows and drop duplicates in pandas (instead of using the sqlite db to perform these operations).

```
def update_db(new_profiles=None):
    global profiles
    if not new_profiles is None:
        if len(new_profiles)>0:
            if not profiles is None:
                profiles=profiles.append(new_profiles)
                profiles.set_index('jobid',inplace=True)
                profiles.drop_duplicates(inplace=True)
                profiles.reset_index(inplace=True)
            else:
                profiles = new_profiles
    #push the new 'profiles' records to the sqlite database
    db.update_table(profiles,'profile',append=False)
```
