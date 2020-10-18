## description
takes _jobs_ a pandas DataFrame and posts to a pre-determined google spreadsheet location

## module location
report.py

## inputs
* _jobs_ (pandas DataFrame) table of job openings

## output
none. result is that the google spreadsheet is updated

## local parameters
each of these parameters are manually set customized to the spreadsheet
* _wkbid_ (string) unique identifier for the google spreadsheet (workbook), ex : '1JiB-ofvy...'
* _rngid_ (string) string reference range to the tab (sheet) on the spreadsheet ex : 'openings!B2:G'

## imported modules/packages
import gsheet.api as gs

## code
first _engine_ is created as an instance of the custom SheetsEngine wrapper class that uses the Google Sheets python API
the spreadsheet values are converted as string to a list. The existing content on the sheet is cleared, and then
the results are written using custom method _set_rangevalues()_

```
post_jobs_to_gsheet(jobs)
    ...
    engine = gs.SheetsEngine()

    #values is a 2D list [[]]
    values = jobs.values.astype('str').tolist()
    engine.clear_rangevalues(wkbid,rngid)
    #write values - this method writes everything as a string
    engine.set_rangevalues(wkbid,rngid,values)
```
