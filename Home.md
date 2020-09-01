Welcome to the jobsearch wiki!

This is a Python package to automate job search 
	
* project folder C:\Users\taylo\AppData\Local\Programs\Python\Python36\Lib\jobsearch
* Original jupyter notebook C:\Users\taylo\AppData\Local\Programs\Python\Python36\Lib\PyTools\job search report.ipynb

The purpose of this note is to provide information about the available job postings in Singapore. The first part of the exercise will be to use a web scraping technique using python and Singapore MyCareerFutures online job portal, which, unlike many other job boards, has salary information, and also has the nice feature of low latency of search results and a relatively easy web interface. URL link : [MyCareerFuture SG](https://www.mycareersfuture.sg/)

The package uses a custom Python class **JobSearchWebsite** which is able to run the following reports
1. job search report:   screening of # of jobs for a given search criteria such as salary level and keyword/job category
2. [job card report](https://github.com/taylorhickem/jobsearch/wiki/job-card-report)     report of job openings from a query with select information fields (salary, posted date, ..) 