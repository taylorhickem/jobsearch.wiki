## description
This function parses information from individual job cards from a query search from the [MyCareerFuture SG website](https://www.mycareersfuture.gov.sg/) so that the search can provide more detailed information about postings than just the total count.  

This feature performs several overall steps. 

1. Identify the list of job cards card           
2. Fetch a job card and all of it's containing information
3. Parse the desired fields
4. Page through multiple pages of job cards in a single query
5. run multiple queries for different search keywords and export to csv
6. return output as a pandas DataFrame, update the sqlite database and export to csv

## functions
the feature is performed through combination of several functions in the class **JobSearchWebsite**

class : JobSearchWebsite
new functions :
1. [.update_jobRecords()](https://github.com/taylorhickem/jobsearch/wiki/.update_jobRecords())          update the sqlite database
2. [.jobRecords_query()](https://github.com/taylorhickem/jobsearch/wiki/.jobRecords_query())            returns a pandas DataFrame of jobs from query parameters - salary, search keyword
3. [.get_jobRecords_fromcard()](https://github.com/taylorhickem/jobsearch/wiki/.get_jobRecord_fromcard()) returns a dictionary of job card fields from a jobcard BeautifulSoup **Tag** object

### __JobSearchWebsite__

The __JobSearchWebsite__ class uses the [Selenium python package](https://selenium-python.readthedocs.io/) to load webpages from a url using the 

imported modules from selenium
```
   ...
   from selenium.webdriver.common.keys import Keys
   from selenium.webdriver.chrome.options import Options
   chrome_options = Options()
   chrome_options.add_argument("--headless")
   ...
```

when an instance of the class is created ex : _jobsite_, a local instance of a Chrome webdriver is created and stored to the class property _.driver_. The selenium class __Chrome__ builds the driver from the webdriver _chromedriver.exe_ that is located in the project directory.  
```
class JobSearchWebsite(object):
    ...
    self.parserStr = "html5lib"
    def __init__(self,..):
        ...
        self.loadDriver()
    ...
    def loadDriver(self):
      self.driver = webdriver.Chrome(executable_path=os.path.abspath('chromedriver'), options=chrome_options)
    ...
```
The version of the driver must match the version of the Chrome browser. The Chrome webdriver latest version can be downloaded from [chromedriver.chromium.org](https://chromedriver.chromium.org/downloads)

If the versions don't match, selenium package will raise an exception :
```
   raise exception_class(message, screen, stacktrace)
     selenium.common.exceptions.SessionNotCreatedException: Message: session not created: This version of ChromeDriver only 
     supports Chrome version 85 
```

the class function _.refresh_pageSoup()_ calls the _driver_ to fetch the page html source from a url as string and converts it into a __BeautifulSoup__ object
```
   ...
    def refresh_pageSoup(self, qryURL):
        self.driver.get(qryURL)
        time.sleep(2)
        pageStr = self.driver.page_source
        self.pageSoup = bs4.BeautifulSoup(pageStr,self.parserStr)
   ...
```
 
###  [.update_jobRecords()](https://github.com/taylorhickem/jobsearch/wiki/update_jobRecords())

The report is created through repeated query calls to .jobRecords_query() in a loop for different salary and search keywords _search_. Each of these queries is appended cumulatively so that all of the records are collected into one **DataFrame** _jobs_. Duplicates are dropped on the key _jobid_ and _jobs_ is exported to a table in the sqlite database and exported to csv.

###  [.jobRecords_query()](https://github.com/taylorhickem/jobsearch/wiki/.jobRecords_query())

1. Identify the list of job cards card           

from the page source, each job card x is contained in a section of the main source code using a 'div id' HTML tag. 

` <div id = "job-card-x" ...
`

The list of cards is obtained using the BeautifulSoup **Tag** class recursive function .find_all(_htmlTag_) which generates a list of child **Tag** objects with the matching _htmlTag_.  The cards are converted into a job using the **JobSearchWebsite** method .get_jobRecord_fromcard()

`                    jobs = pd.DataFrame.from_records([self.get_jobRecord_fromcard(x) for x in cards])
`

###  [.get_jobRecords_fromcard()](https://github.com/taylorhickem/jobsearch/wiki/.get_jobRecord_fromcard())

2. Fetch a job card and all of it's containing information

Any given card can be accessed from the list 

` card = cards[i]
`

### 3. Parse the desired fields
Total 5 fields were selected to be parsed for each job

1. salary (int)
2. position title (str)
3. posted date (datetime.date)
4. company name (str)          

5. job id (str)

a job is a dictionary list of each of the fields and their values. Each field is parsed following a similar general technique with some specific final clean-up unique to each field.  Each card is also a **Tag** object and the recursive feature of the html tags is utilized to isolated the fields. The script looks for a unique identifier string to find the specific _htmltag_ that uniquely identifies the field in a similar way that the card was isolated from the page source code.  

#### salary
the _htmltag_ for salary is 'lh-solid' and it is a 'div' tag.   the raw string contains $ and a comma ',' so the later portion of the parser performs these operations to convert it into an integer. 

```
def get_salaryHigh_fromcard(cardObj):
   salary_divTag = 'lh-solid'   #unique tag identifier for the salary information 
   divTags = cardObj.find_all('div')
   salaryDiv = [y for y in [x for x in divTags if
                            x.has_attr('class')] if salary_divTag in y['class']][0]
   salaryHighStr = salaryDiv.text.split('to')[1] #$8,000 (str)
   salaryHigh = int(salaryHighStr.replace(',', '').replace('$', '')) #8000 (int)
   return salaryHigh

``` 

| field  | tag type | tag label |
| ------------- | ------------- | ------------- |
| salary | div  | lh-solid  |
| position title  | h1  | job-title  |
| company name  | p  | company-hire-info__company  |
| last posted date  | section  | last-posted-date  |
| job id (url)  | a  | JobCard__card  |

#### posted date
the total section contains many sub-sections, which are isolated using regular expression method .search() and two unique identifier strings on the left and right of the posted date target string.

`   postedStr = re.search(leftbloc + '(.*)' + rightbloc, str(postedSection)).group(1)
`

the left identifier  is data-cy="job-card__last-posted-date">
the right identifier is ` "</span></section>"`

the format of the string is 'today' 'yesterday' or 'x days ago'. The code uses datetime.datetime.today() and datetime.timedelta() to get today's date and conver this string into a date.