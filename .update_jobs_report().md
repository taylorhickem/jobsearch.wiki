## description
.bat file _update_jobs_report.bat_ desktop script to call the python package and run the jobs report _report.update_jobs_report()_

## inputs/outputs
none. The search criteria settings are hard-coded in the python code and results are saved to the sqlite database and posted to google spreadsheet using [post_jobs_to_gsheet()](https://github.com/taylorhickem/jobsearch/wiki/post_jobs_to_gsheet())

## setup
the .bat file is on the desktop hard disc and can be run by double-clicking.
to to create a new .bat file, copy the code and update the url ..\jobsearch\ to points to the local copy of the python package

## .bat code
```
   cd /d ..\jobsearch\ & start cmd /k ".\venv\Scripts\activate && python report.py update_jobs_report"
```

## python code
_update_jobs_report()_ in module _report.py_

the script loads _jobsite_, an instance of the JobSearchWebsite class, and then uses _jobsite_ to run _update_jobRecords()_
the search criteria parameters _salaryLevels_ and _categories_ are manually hard-coded in the _update_jobs_report()_ script
the resulting job openings are saved to the local sqlite database by _jobsite_, and then posted to a google spreadsheet using [post_jobs_to_gsheet()](https://github.com/taylorhickem/jobsearch/wiki/post_jobs_to_gsheet())

```
update_jobs_report()
    ...
    load() #creates an instance of JobSearchWebsite object "jobsite"
    ... 
    jobsite.set_report_parameters(salaryLevels,categories)
    jobsite.update_jobRecords()
    jobs = jobsite.jobs['records']

    #02 post the results to the google spreadsheet
    post_jobs_to_gsheet(jobs)
    print('jobs report updated.')

```