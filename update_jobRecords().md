### class : JobSearchWebsite
main page [job card report](https://github.com/taylorhickem/jobsearch/wiki/job-card-report/)

### description 
ceates a csv report of job openings

### output
None, exports a csv file to hard disc

### inputs
None, query settings are specified prior to calling this method using .set_report_parameters()

### sample code
sample code calling .update_jobRecords() from a **JobSearchWebsite** object named _jobsite_

```
    categories = ['Consulting','Engineering','Design']
    salaryLevels = [6000]
    jobsite = JobSearchWebsite()
    jobsite.load()
    jobsite.set_report_parameters(salaryLevels,categories)
    jobsite.update_jobRecords()

```
The report is created through repeated query calls to [.jobRecords_query()](https://github.com/taylorhickem/jobsearch/wiki/.jobRecords_query()) in a loop for different salary and search keywords _cat_. Each of these queries is appended cumulatively so that all of the records are collected into one **DataFrame** _jobs_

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