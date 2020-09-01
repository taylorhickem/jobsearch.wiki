## .jobsearchQuery()
### class : JobSearchWebsite

### output
qryResult (Dict) {‘query jobs’:, ‘total jobs’:}

### inputs
1. salary (int)
1. category (str)
1. employmentType (str)

The job search query takes the salary, category (keyword) str and employmentType and converts them into a URL query.  The selenium webdriver fetches the page source from the URL query and then converted into a Beautiful Soup object.