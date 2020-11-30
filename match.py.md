## description
this module applies the scoring algorithm, assigns a match score in order to screen the list of job profiles and posts the results to the gsheet.

## use the module

### python environment
after importing the module call _.load()_ before calling any of the module procedures.  _.screen_jobs()_ applies the match score algorithm from the existing tag libraries and pushes the updated screened jobs to the gsheet user interface.
```
>import match
>match.load()
>match.screen_jobs()
```
call _.update_tags()_ to manually review and update the bigrams in the tag library either to score the tags for qualification match or to identify new junk to be filtered out. The resulting bigrams are exported to a *.csv file 'bigrams.csv'.
```
...
>match.update_tags()
```

## external dependencies
```
import numpy as np
import pandas as pd
import datetime as dt
```
## imported modules from this package
1. [database.py](https://github.com/taylorhickem/jobsearch/wiki/database.py)
2. [mcf_profile.py](https://github.com/taylorhickem/jobsearch/wiki/mcf_profile.py)
3. [text.py](https://github.com/taylorhickem/jobsearch/wiki/text.py)
4. [report.py](https://github.com/taylorhickem/jobsearch/wiki/report.py)

```
import database as db
import mcf_profile as prf
import text as tx
import report
```

## module variables
1. profiles : pandas __DataFrame__ of job profiles
2. matches : pandas __DataFrame__ of the match scores by job id
3. screened : pandas __DataFrame__ of the screened list of jobs posted to the gsheet user interface
4. [SEARCH_CONFIG](https://github.com/taylorhickem/jobsearch/wiki/config#search_configjson) : {} search config json as a python dictionary containing search configuration parameters. The module creates a local copy of the json using [database.py](https://github.com/taylorhickem/jobsearch/wiki/database.py)

## load()
loads the dependent modules [database.py](https://github.com/taylorhickem/jobsearch/wiki/database.py) as _db_, [text.py](https://github.com/taylorhickem/jobsearch/wiki/text.py) as _tx_ and loads the local [SEARCH_CONFIG](https://github.com/taylorhickem/jobsearch/wiki/config#search_configjson) json as a python {} dictionary.

```
def load():
    db.load()
    tx.load()
    load_config()

def load_config():
    global SEARCH_CONFIG
    SEARCH_CONFIG = db.CONFIG_FILES['search']['data']
```

## procedures
1. [.load_job_profiles()](https://github.com/taylorhickem/jobsearch/wiki/match.py/#load_job_profiles) loads job profiles from sql, append fields from job card, group by industry and add the rank field _salary_pct_ (within-industry salary percentile).
2. [.screen_jobs()](https://github.com/taylorhickem/jobsearch/wiki/.screen_jobs()) screens jobs based on qualification match by keyword tags and job post age (in weeks)
5. [.update_tags()](https://github.com/taylorhickem/jobsearch/wiki/match.py/#update_tags) gets an updated set of bigram tags from the job profiles and exports to 'bigrams.csv' for user to review and update the tag libraries

### .load_job_profiles()
loads job profiles from sql, append fields from job card, group by industry and add the rank field _salary_pct_ (within-industry salary percentile).

loads the jobs (job cards) and profiles (full-page job profile) from sqlite tables 'job' and 'profile'. Creates local variable _profiles_ as pandas __DataFrame__ as the local working copy. 
```
def load_job_profiles():
    ...
    jobs = db.get_jobs()
    prf.load(db_only=True)
    profiles = prf.profiles.copy()
    ...
```
combine the two datasets _jobs_ and _profiles_ using the unique _jobid_, convert date format for _closing_date_ field to __datetime.date__
```
    ...
    profiles = pd.merge(profiles,jobs,on='jobid')
    profiles['closing_date'] = profiles['closing_date'].apply(lambda x:x.date())
    ...
```
use the 'focus' industries in tag library 'ic' to group by industry and add a new field _salary_pct_ (within-industry salary percentile) as a proxy measure for role rank. Since it is possible for a single post to have multiple industry classifications, this method can create multiple records for the same _jobid_ in different industries.  The pandas method _.drop_duplicates_ drops these duplicate entries and only keeps one industry and _salary_pct_ for each _jobid_
  
```
    ...
    def get_profiles_by_ic(profiles,ic):
        hasic = profiles[~profiles.industry_classification.isnull()].copy()
        subset = hasic[hasic.industry_classification.str.contains(ic)]
        return subset
    ...
    ics = get_ics('focus')
    subsets = []
    for ic in ics:
        subset = get_profiles_by_ic(profiles,ic)
        subset['salary_pct'] = subset.salaryHigh.rank(pct=True)
        subset['ic'] = ic
        subsets.append(subset)

    profiles = pd.concat(subsets)
    profiles.drop_duplicates(subset=['jobid'],inplace=True)
    ...
```
set the index to _jobid_
```
    ...
    profiles.set_index('jobid',inplace=True)
```

### .screen_jobs()
Screens jobs based on qualification match by keyword tags and job post age (in weeks)
The inputs are the job and tag tables and there are two outputs - an updated sqlite table ‘match’ and the screened jobs posted to gsheet.

The process is divided into two general steps - scoring and filtering. Scoring cleans up and deranks the title and extract bigram tags, calculates _match_auto_ from the clean,deranked title from the extracted tags and the role rank : _salary_pct_.  The screened table filters based on the match score and current applications based on number of weeks from today to the posted_date. see [.screen_jobs()](https://github.com/taylorhickem/jobsearch/wiki/.screen_jobs()) for details.

### .update_tags()
gets an updated set of bigram tags from the job profiles and updates the keyword library in gsheet for the user to review and update. 

After loading the job profiles using [.load_job_profiles()](https://github.com/taylorhickem/jobsearch/wiki/match.py/#load_job_profiles) the tags are synchronized between gsheet and sql using [.push_tag_gsheets_to_sql()](https://github.com/taylorhickem/jobsearch/wiki/text.py#push_tag_gsheet_to_sql). All future queries with the tag libraries are from the sqlite database.

```
def update_tags():
    ...
    tx.push_tag_gsheets_to_sql()
    ...
```
Once the profiles are loaded, new bigrams are stored to _bigrams_ __DataFrame__ using the method [.get_new_bigrams()](https://github.com/taylorhickem/jobsearch/wiki/text.py#get_new_bigrams)
```
    ...
    bigrams = tx.get_new_bigrams(profiles,export=True)
    ...
```

the bigrams are compared to current tag library and split into _new_tags_ and _current_tags_
```
    ...
    if len(bigrams)>0:
        lib = tx.tag_tbls['title']['data'].set_index('tag').copy()
        current_tags = list(set(bigrams.index).intersection(set(lib.index)))
        new_tags = list(set(bigrams.index).difference(set(lib.index)))
    ...
```
update the counts for existing tags using __DataFrame__ _.update()_
```
        ...
        if len(current_tags) > 0:
            #current_bg = lib.loc[current_tags]
            lib.update(bigrams.loc[current_tags])
        if len(new_tags)>0:
            new_bg = bigrams.loc[new_tags]
        ...
```
append new bigram tags to current library using pandas _.concat()_. Considers for the possible scenario where either there is no initial tag library (title = new) or if there are no new tags to update (title = current).
```
        ...
        scenario = 2*int(len(current_tags) > 0) + int(len(new_tags)>0)
        if scenario == 3:   # current + new (append)
            title = pd.concat([lib,new_bg])
        elif scenario == 2: # current only (title = current)
            title = lib
        else:               # new only (title = new)
            title = new_bg
            title['industry'] = np.nan
            title['score'] = np.nan
        ...
```
sort tags by industry and score
```
        ...
        title.reset_index(inplace=True)
        title.sort_values(['industry', 'count'], ascending=[True,False], inplace=True)
        ...
```
push updates to gsheet for the user to manually review the bigram tags and update the tag libraries accordingly.
```
        ...
        rng_code = tx.tag_sheets['title']['name']
        db.post_to_gsheet(title,rng_code,input_option='USER_ENTERED')
```