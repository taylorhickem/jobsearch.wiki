## module description
This module is intended to be the primary user interface to access the standard processes and reports for the package. If any of the modules functions are accessed directly they may or may not work as expected, but anything that is called from reports is expected to work reliably and predictably. Below is a list of the supported processes.

## processes
* [update_jobs_report()](https://github.com/taylorhickem/jobsearch/wiki/report.py#update_jobs_report) : no arguments, pulls new job openings from MyCareerFutures website, stores them in the db and then runs _screen_jobs()_ to filter relevant jobs and updates results to gsheet
* [screen_jobs()](https://github.com/taylorhickem/jobsearch/wiki/report.py#screen_jobs) : no arguments, analyzes the jobs in the db, assigns a match score, filters by best match, most recent jobs and updates the screened jobs to the gsheet
* [update_job_profiles()](https://github.com/taylorhickem/jobsearch/wiki/report.py#update_job_profiles) : [_limit_ = max number of records to query], extracts structured fields and description from the job profile url and stores the records to the db

## using the module
### from cmd line
To call a known _process_, use the general format >python report.py _process_ _argument1, argument2, .._ 
```
\jobsearch>python report.py update_job_profiles 20
```

### from python environment
In the python environment the call is similar to the cmd. There is no need to call _load()_ if it needs to be called it will be called in the specific process script
```
>>>import report
>>>report.update_job_profiles(20)
```
## imported modules in this package
* [mcf_profile.py](https://github.com/taylorhickem/jobsearch/wiki/mcf_profile.py)
* agent.py
* [database.py](https://github.com/taylorhickem/jobsearch/wiki/database.py)
* [match.py](https://github.com/taylorhickem/jobsearch/wiki/match.py)

## imported external modules
```
import sys
import time
import datetime as dt
import bs4 # not used
import re
import pandas as pd
```

## module variables
* jobsite : a __JobSearchWebsite__ object

## update_jobs_report()
Fetches new job openings from MyCareerFutures website based on search criteria, stores into sqlite db and pushes to gsheet. Also runs _screen_jobs()_ to filter down likely matches. Search criteria = salaryLevels and categories. The search criteria are hard-coded in the update_jobs_report() script.  See [update_jobs_report()](https://github.com/taylorhickem/jobsearch/wiki/.update_jobs_report()) for more details

### from cmd line
fetch new job openings, screen and update to gsheet
```
   \jobsearch>python report.py update_jobs_report
```

## screen_jobs()
screens jobs based on qualification match and age of the post. This process does not make a fetch call to MyCareerFutures website and only performs operations on the database and pushes to gsheet, so it can be re-run over and over and process a large number of job records relatively quickly. The process is divided into two general steps - scoring and filtering. See [match.screen_jobs()](https://github.com/taylorhickem/jobsearch/wiki/.screen_jobs()) for more details.

### from cmd line
screen job openings and update to gsheet
```
   \jobsearch>python report.py screen_jobs
```
### module code
used by autorun() which calls the process _screen_jobs()_ from _match.py_

```
def autorun():
        ...
        elif process_name == 'screen_jobs':
            screen_jobs()
        ...

def screen_jobs():
    match.load_db()
    match.screen_jobs()
```

## update_job_profiles()
Gets the list of jobids which don't yet have a corresponding profile and queries the job profile pages, then for each jobid calls get_profileRecord() to extract the 5 structured fields and the description section. At the end stores the results into sqlite table 'profile'. see [mcf_profile.update_job_profiles()](https://github.com/taylorhickem/jobsearch/wiki/mcf_profile.py#update_job_profiles) for more details.

### from cmd line
run update for the 20 most recent jobs which don't yet have a profile
```
   \jobsearch>python report.py update_job_profiles 20
```

### module code
used by autorun() which calls the process from [mcf_profile.py](https://github.com/taylorhickem/jobsearch/wiki/mcf_profile.py)
```
def autorun():
        ...
        elif process_name == 'update_job_profiles':
            if len(sys.argv)>2:
                limit = int(sys.argv[2])
                update_job_profiles(limit)
            else:
                update_job_profiles()
        ...

def update_job_profiles(limit=200):
    #200 records takes ~ 15 minutes
    mcf_profile.load()
    mcf_profile.update_job_profiles(limit)
```

## methods (other than processes)
* autorun()
* load()

## autorun()
autorun provides the cmd line interface access various reports in the package.  As the name implies, it runs whenever the module is run by calling _report.py_ but is ignored when the module is imported. 

This feature is accomplished using the familiar python pattern :

```
if __name__ == "__main__":
    autorun()
```
the autorun works with _sys.argv_ to interface with the caller arguments. The first argument names the process, and the subsequent parameters would be specific to that process. 

```
def autorun():
    if len(sys.argv)>1:
        process_name = sys.argv[1]
        if process_name == 'update_jobs_report':
            update_jobs_report()
        ...
        elif process_name == 'screen_jobs':
            screen_jobs()
        ...
    else:
        print('no report specified')
```

## load()
creates an instance of _jobsite_ and loads the sqlite database in module _db_

```
def load(db_only=False):
    global jobsite
    if not db_only:
        if jobsite is None:
            jobsite = agent.JobSearchWebsite()
    db.load()
```



