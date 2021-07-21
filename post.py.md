## module description ##
This module uses the procedure [.update_new_posts()](https://github.com/taylorhickem/jobsearch/wiki/.update_new_posts()) which uses responses from a google form to add new posts to database tables job and profile

## using the module ##
### from cmd line ###
```
>python report.py update_new_posts
```
### from python environment ### 
```
import post
post.load()
post.update_new_posts()
```

## sqlite db tables used ##
* profile: profiles (job post) including description
* job: job summary (job card) with basic information

## external dependencies ##
```
import datetime as dt
import pandas as pd
```

## imported modules from this package ##
1. database

```
import database as db
```

## module variables ##
* posts: pandas __DataFrame__ object of posts from gsheet manual form responses
* jobs: pandas __DataFrame__ import of sqlite table _job_
* profiles: pandas __DataFrame__ import of sqlite table _profile_

## methods ##
* load()
* [.update_new_posts()](https://github.com/taylorhickem/jobsearch/wiki/.update_new_posts())
* jobs_from_posts()
* profiles_from_posts()
* jobid_from_post()

## load() ##
loads the job and profile tables from sqlite database

```
def load():
   ...
    if db.table_exists('job'):
        jobs = db.get_table('job')
    if db.table_exists('profile'):
        profiles = db.get_table('profile')
```

## update_new_posts() ##
see [.update_new_posts()](https://github.com/taylorhickem/jobsearch/wiki/.update_new_posts()) for documentation
uses post responses from a google form to add new posts to database tables job and profile

## jobs_from_posts() ##
creates new job records from posts, adds extra field _src_methodid_ = 1 to 
indicate that the post was manually added and adds extra field _urlid_ with null value.
converts posted_date to string.

```
   ...
      new_posts = posts[posts.jobid.isin(jobids)].copy()
      new_posts['src_methodid'] = 1
      new_posts['urlid'] = None
      new_posts['posted_date'] = new_posts['posted_date'].apply(
          lambda x: dt.datetime.strftime(x, '%Y-%m-%d'))
      new_jobs = new_posts[jobs.columns].copy()
```

## profiles_from_posts() ##
creates new profile records from posts, adds extra field for _mcf_ref_ with null value

```
   ...
      new_profiles = posts[posts.jobid.isin(jobids)].copy()
      new_profiles['mcf_ref'] = None
      new_profiles = new_profiles[profiles.columns].copy()
```

## jobid_from_post() ##
creates a new unique jobid in the form _source-timestamp_time(as int)-posted_date(as date yyyy-mm-dd)_

```
def jobid_from_post(source, timestamp_str, posted_date):
    time_str = timestamp_str[-8:].replace(':', '')
    posted_str = dt.datetime.strftime(posted_date, '%Y-%m-%d')
    jobid = '-'.join([source, time_str, posted_str])
    return jobid
```

