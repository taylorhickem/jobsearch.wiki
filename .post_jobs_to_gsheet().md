## description
takes _jobs_ a pandas DataFrame and posts to a pre-determined google spreadsheet location

## module location
_database.py_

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
the workbook id, range id are stored in a dictionary GSHEET_CONFIG where the ranges are stored with a key _rng_code_ ex : 'openings'

```
    wkbid = GSHEET_CONFIG['wkbid']
    rngid = GSHEET_CONFIG[rng_code]
```

first _gs_engine_ is created as an instance of the custom SheetsEngine wrapper class that uses the Google Sheets python API

``` ...
    gs_engine = gs.SheetsEngine()
    ...
```

the spreadsheet values are converted as string to a list. The existing content on the sheet is cleared, and then
the results are written using custom method _set_rangevalues()_


```
def post_to_gsheet(df,rng_code):
    ...
    #values is a 2D list [[]]
    values = df.values.astype('str').tolist()
    gs_engine.clear_rangevalues(wkbid,rngid)
    #write values - this method writes everything as a string
    gs_engine.set_rangevalues(wkbid,rngid,values)
```
