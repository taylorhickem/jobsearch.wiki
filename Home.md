Welcome to the jobsearch wiki!

This is a Python package to automate job search. Checkout this article [Use BeautifulSoup and feature extraction in Python to automate the job search process](https://helva.medium.com/use-beautifulsoup-and-feature-extraction-in-python-to-automate-the-job-search-process-77ebbe4e4128) for an introduction to the general problem of screening job posts as a candidate and how jobsearch uses popular 3rd party python packages to scrape the Singapore job portal webpage MyCareerFutures, extract features to screen the posts and present the candidate with a managable screened list of jobs to focus their attention on.
	
The purpose of this package is to provide information about the available job postings in Singapore. This package uses a web scraping technique using python and Singapore MyCareerFutures online job portal, which, unlike many other job boards, has salary information, and also has the nice feature of low latency of search results and a relatively easy web interface. URL link : [MyCareerFuture SG](https://www.mycareersfuture.sg/). The package uses a custom Python class **JobSearchWebsite** which is able to run the reports using __selenium__ Chrome webdriver, __bs4__ BeautifulSoup to navigate the source html code and __scikit-learn__, __nltk__ packages for analysis of unstructured text data. It also interfaces with sqlite using __sqlalchemy__ and interfaces with __Google Spreadsheet API__ to create an easy-to-use user interface for interacting with the report output.

The primary user interface is the _report_ module. To get started go to [report.py](https://github.com/taylorhickem/jobsearch/wiki/report.py) to see how to access the package reports and processes.  The user can access the package either in python environment or from the command line. 

## example : run report from cmd line
fetch new job openings, screen and update to gsheet

```
   \jobsearch>python report.py update_jobs_report
```

if successful, if you follow the link to the google spreadsheet you should see it updated with a fresh set of screened job openings based on your (1) search criteria used in the MyCareerFutures query and (2) library of keyword tag scores.

## reports
1. [update_jobs_report()](https://github.com/taylorhickem/jobsearch/wiki/.update_jobs_report()) : no arguments, pulls new job openings from MyCareerFutures website, stores them in the db and then runs screen_jobs() to filter relevant jobs and updates results to gsheet
2. [screen_jobs()](https://github.com/taylorhickem/jobsearch/wiki/.screen_jobs()) : no arguments, analyzes the jobs in the db, assigns a match score, filters by best match, most recent jobs and updates the screened jobs to the gsheet
3. [update_job_profiles()](https://github.com/taylorhickem/jobsearch/wiki/mcf_profile.py#update_job_profiles) : [limit = max number of records to query], extracts structured fields and description from the job profile url and stores the records to the db

## Chrome webdriver
from time to time you will need to download and [update your Chrome webdriver version](https://github.com/taylorhickem/jobsearch/wiki/Chrome-webdriver-version-update) to match your browser version.

## disclaimer on standards, nomenclature, best practices
This package, and the wiki, were developed with a practitioner's understanding of terms and concepts in all of the supporting functions - html, sql databases, google sheets or python in general. Given that limitation, some of the terms, concepts and methods used in this package and the documentation may not match 100% with how they are conventionally applied within the community of practice. The primary aim of the wiki is at least to be internally self-consistient with terms and concepts.  If you see something in either the code or the documentation that you think could improve either the performance of the program, or bring the code and/or documentation into better alignment with established conventions and best practices, your suggestions and feedback would be greatly appreciated!