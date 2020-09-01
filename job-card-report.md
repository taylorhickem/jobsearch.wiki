## description
This function parses information from individual job cards from a query search from the [MyCareerFuture SG website](https://www.mycareersfuture.gov.sg/) so that the search can provide more detailed information about postings than just the total count.  

This feature performs several overall steps. 

1. Identify the list of job cards card           
2. Fetch a job card and all of it's containing information
3. Parse the desired fields
4. Page through multiple pages of job cards in a single query
5. run multiple queries for different search keywords and export to csv
6. return output as a pandas DataFrame and export to csv

## new functions
the feature is performed through combination of several new functions in the class **JobSearchWebsite**

class : JobSearchWebsite
new functions :
1. .update_jobRecords()          creates a csv report of job openings
2. .jobRecords_query()            returns a pandas DataFrame of jobs from query parameters - salary, search keyword
3. .jobsearch_URLquery()        returns a pandas DataFrame from a single page query
4. .get_jobRecord_fromcard() returns a dictionary of job card fields from a jobcard BeautifulSoup **Tag** object
 

###  .update_jobRecords()

sample code for calling .update_jobRecords() from a **JobSearchWebsite** object _jobsite_

```
    categories = ['Consulting','Engineering','Design']
    salaryLevels = [6000]
    jobsite = JobSearchWebsite()
    jobsite.load()
    jobsite.set_report_parameters(salaryLevels,categories)
    jobsite.update_jobRecords()

```
The report is created through repeated query calls to .jobRecords_query() in a loop for different salary and search keywords _cat_. Each of these queries is appended cumulatively so that all of the records are collected into one **DataFrame** _jobs_

```
    def update_jobRecords(self):
        ...
        for salary in self.salaryLevels:
            for cat in self.categories:
                    ....
                    jobs = self.jobRecords_query(salary, cat, self.employmentType)

```
duplicates are dropped on the key _jobid_ and _jobs_ is exported to csv

```
            self.jobs['records'] = self.jobs['records'].append(jobs)
            self.jobs['records'].drop_duplicates(subset=['jobid'],inplace=True)
            ....
        self.jobs['records'].to_csv(self.jobs['filename'],index=False)

```

###  .jobRecords_query()
1. Identify the list of job cards card           

from the page source, each job card x is contained in a section of the main source code using a 'div id' HTML tag. 

` <div id = "job-card-x" ...
`

The list of cards is obtained using the BeautifulSoup **Tag** class recursive function .find_all(_htmlTag_) which generates a list of child **Tag** objects with the matching _htmlTag_.  

```
             cards = [y for y in [x for x in self.pageSoup.find_all('div')
                                 if x.has_attr('id')] if self.cardTag in y['id']]

```

The cards are converted into a job using the **JobSearchWebsite** method .get_jobRecord_fromcard()

`                    jobs = pd.DataFrame.from_records([self.get_jobRecord_fromcard(x) for x in cards])
`

###  .get_jobRecord_fromcard()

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

#### position title
the _htmltag_ is 'job-title' and it is an 'h1' tag.   

#### posted date
the _htmltag_  is 'last-posted-date' and it is an 'section' tag.   
the total section contains many sub-sections, which are isolated using regular expression method .search() and two unique identifier strings on the left and right of the posted date target string.

`   postedStr = re.search(leftbloc + '(.*)' + rightbloc, str(postedSection)).group(1)
`

the left identifier  is data-cy="job-card__last-posted-date">
the right identifier is ` "</span></section>"`

the format of the string is 'today' 'yesterday' or 'x days ago'. The code uses datetime.datetime.today() and datetime.timedelta() to get today's date and conver this string into a date.

```
def get_posted_date_fromcard(cardObj):
   posted_keyword = 'last-posted-date' #unique tag identifier
   postedSection = [y for y in cardObj.find_all('section') if posted_keyword in str(y)][0]
   leftbloc = 'data-cy="job-card__last-posted-date">'
   rightbloc = '</span></section>'
   postedStr = re.search(leftbloc + '(.*)' + rightbloc, str(postedSection)).group(1)
   leftbloc2 = 'Posted '
   daysStr_1 = re.search(leftbloc2 + '(.*)', postedStr).group(1)

   #convert from x days ago to datetime.date
   todayDate = dt.datetime.today().date()
   if daysStr_1 == 'today':
       postedDate = todayDate
   else:
       rightbloc2 = ' days ago'
       dayShift = int(re.search('(.*)' + rightbloc2, daysStr_1).group(1))
       postedDate = todayDate-dt.timedelta(days=dayShift)
   return postedDate
```

#### company name
the _htmltag_ is  'company-hire-info__company' and it is a 'p' tag.   

#### job id
the job id is the url with the front /job/ removed. 
The _htmltag_ is 'JobCard__card' and it is a 'a' (hyperlink) tag.   

###  .jobRecords_query() 
4. page through multiple pages of job cards and 6. return output as a DataFrame

each of the job card dictionaries is converted into a pandas DataFrame 

`jobs = pd.DataFrame.from_records([self.get_jobRecord_fromcard(x) for x in cards])`

The page is advanced using a while loop and a page counter that is advanced in each loop. Once a page is queried with no job cards the whlie loop exits.  each pandas DataFrame for each call is appended so that at the end of the function there is one DataFrame _jobs_ which contains all of the records from the loop

```
        cardcount = 1; page = 0
        while cardcount > 0:
            qryURL = self.jobsearch_URLquery(salary, category, employmentType, page)
            self.refresh_pageSoup(qryURL)

            # list of cards using the tag 'job-card-'
            cards = [y for y in [x for x in self.pageSoup.find_all('div')
                                 if x.has_attr('id')] if self.cardTag in y['id']]
            cardcount = len(cards)
            if cardcount > 0:
                # create DataFrame object from card objects
                if page == 0:
                    jobs = pd.DataFrame.from_records([self.get_jobRecord_fromcard(x) for x in cards])
                else:
                    morejobs = pd.DataFrame.from_records([self.get_jobRecord_fromcard(x) for x in cards])
                    jobs = jobs.append(morejobs)
            page = page + 1

```
