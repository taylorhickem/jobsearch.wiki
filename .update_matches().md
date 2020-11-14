## module
match.py

## imported modules and packages
```
import database as db
import text as tx
```

## description
uses [text.run_jobtitle_report()](https://github.com/taylorhickem/jobsearch/wiki/text.py#run_jobtitle_report) to cleanup title, extract tags and score the clean title.
stores results in DatFrame _titles_. Uses _database.update_match()_ to update the sqlite _match_ table

code 

cleanup title, extract tags, score title, store result in _titles_
```
    ...
    tx.load_jobs(jobs)
    tx.load_tags(tags)
    tx.run_jobtitle_report()
    titles = tx.jobs['titles'].copy()
    ...
```
update the sqlite table _match_

```
    ...
    fields = ['jobid','clean_title','match_auto']
    matches = titles[fields].copy()
    db.update_match(matches)
```