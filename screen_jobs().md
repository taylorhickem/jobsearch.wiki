## module
_match.py_ with wrapper in _report.py_ uses _text.py_ for the text analysis and scoring

## description
screens jobs based on matching keyword tags. 
The process is divided into two general steps - scoring and filtering and 5 sub-processes

1. _text.py_ cleanup title and extract tags
2. _text.py_ score the clean title from extracted tags.
3. The screened table drops the reject scores and filters for current applications based on posted_date by week
4. The inputs are the job and tag tables and there are two outputs an updated sqlite table ‘match’ 
5. The screened jobs are then posted to gsheet.

## call

### from python environment

```
   import match
   ...
   match.load_db()
   match.screen_jobs()   
```

### from command line

```
    ...\jobsearch>python report.py screen_jobs
```
## module/package dependencies
```
   import pandas as pd
   import datetime as dt
   import text as tx
   import database as db
   import report
```

## local variables

### input
* _tags_ DataFrame of tags with fields [tag, tag_type, group, score]
* _jobs_ DataFrame of open positions

### output
* _matches_    DataFrame of positions with match scores fields = [jobid, clean_title, match_auto]
* _screened_ DataFrame of positions with match score, clean title and filter to reject non-matches, sorted by match score and week

## sub-functions 
1. update_matches()     scores positions using text.py, current openings and the tags table. 
2. update_screened()    drops the rejected positions and filters for recent based on posted_date

## update_matches()
uses _text.run_jobtitle_report()_ to extract tags and calculate the match score, then
filters the results and updates the sqlite db table 'match' using _database.update_match()_

code
```
def score_positions():
    ...
    tx.load_jobs(jobs)
    tx.load_tags(tags)
    tx.run_jobtitle_report()
    titles = tx.jobs['titles'].copy()

def update_matches():
    ...
    score_positions()
    #fields to keep : jobid, clean_title, match_auto
    fields = ['jobid','clean_title','match_auto']
    matches = titles[fields].copy()
    db.update_match(matches)
```

## update_screened() 
drops the rejected positions and filters for recent based on posted_date, then posts to gsheet
uses _add_weeks()_ to add new field _week_ - the # of weeks from the current week

``` ...
    weeks = FILTER_SETTINGS['age_weeks']
    fields = ['match_auto','clean_title','company_name','salaryHigh','week',
              'posted_date','position_title','urlid','jobid'] # for reordering, filtering columns
    screened = jobs.merge(titles[['jobid', 'clean_title', 'match_auto']], on='jobid')
    screened = add_weeks(screened)
    recent = screened[screened['week'] <= weeks]
    keep = recent[recent.match_auto != -1]
    screened = keep[fields].sort_values(['week', 'match_auto'], ascending=(True, False))
    #post to gsheet
    db.post_to_gsheet(screened,'screened')
```
### add_weeks()
create a new field _week_ from posted_date (as string) using datetime package.
1. convert the field _posted_date_ from type string to date
2. calculate the #week as the difference in the monday of the posted date vs the monday of the current week
   the monday of a date x uses _report.get_monday()_ which computes monday = x-x.weekday(), 
   where _datetime.weekday()_ is a built-in function of datetime object

code

```
def add_weeks(df):
    df['date'] = df.apply(lambda x: dt.datetime.strptime(
        x.posted_date, '%Y-%m-%d').date(),axis=1)
    del df['posted_date']
    df.rename(columns={'date': 'posted_date'}, inplace=True)
    df['monday'] = report.get_mondays(df['posted_date'])
    monday = report.get_monday(dt.datetime.today().date())
    df['week'] = df.apply(lambda x: int((monday - x.monday).days / 7), axis=1)
    del df['monday']
    return df
```