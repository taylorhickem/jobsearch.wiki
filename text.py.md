## description
module for text analysis of job profile information.

## dependencies
```
import ssl
import re
from nltk.corpus import stopwords
import string
import pandas as pd
import numpy as np
import database as db
```

## static variables
* tag_sheets {} dictionary of tag libraries as pandas __DataFrame__ from tabs in gsheet
* tag_tbls {} dictionary of tag libraries as pandas __DataFrame__ from tables in sqlite database

## load()
loads the module [database.py](https://github.com/taylorhickem/jobsearch/wiki/database.py) _db_ and then loads the tags from the gsheet and sql.

### .load_tags_gsheet()
uses the [database.py](https://github.com/taylorhickem/jobsearch/wiki/database.py) method _.get_sheet()_ to load the ranges from tabs in the gsheet for user-defined tag libraries = ['title', 'junk', 'rank', 'industries']

each of the tag libraries is loaded to a pandas __DataFrame__ 
```
def load_tags_gsheet():
    ...
    title_tags = db.get_sheet('title_tags')
    ...
```
and then added to the local dictionary _tag_sheets_
```
    ...
    tag_sheets = {'title':{'data':title_tags,
                           'name':'title_tags'},
                  ...
                  }
```

### load_tags_sql()
uses the [database.py](https://github.com/taylorhickem/jobsearch/wiki/database.py) method _.get_table()_ to load tables from the sqlite database for user-defined tag libraries = ['title', 'junk', 'rank', 'ic']

each of the tag libraries is loaded to a pandas __DataFrame__ 
```
def load_tags_sql():
    ...
    title_tbl = db.get_table('title_tag')
    ...
```
and then added to the local dictionary _tag_tbls_
```
    ...
    tag_tbls = {'title':{'data':title_tbl,
                         'name':'title_tag'},
                  ...
                }
```

## functions
1. [.add_clean_deranked_titles()](https://github.com/taylorhickem/jobsearch/wiki/text.py/#add_clean_deranked_titles)
2. [.get_new_bigrams()](https://github.com/taylorhickem/jobsearch/wiki/text.py/#get_new_bigrams)
3. [.get_bigram_matrix()](https://github.com/taylorhickem/jobsearch/wiki/text.py/#get_bigram_matrix)
4. [.cleanup()](https://github.com/taylorhickem/jobsearch/wiki/text.py/#add_cleanup)
5. [.remove_ampersand()](https://github.com/taylorhickem/jobsearch/wiki/text.py/#remove_ampersand)
6. [.push_tag_gsheet_to_sql()](https://github.com/taylorhickem/jobsearch/wiki/text.py/#push_tag_gsheet_to_sql)

### .add_clean_deranked_titles()
adds two new fields _deranked_title_ and _clean_title_ to the profiles table from the field _position_title_ by first clean-up and removing junk to create _clean_title_ and then to remove rank words to create _deranked_title_ from _clean_title_. See [.add_clean_deranked_titles()](https://github.com/taylorhickem/jobsearch/wiki/.add_clean_deranked_titles()) for details.

### .get_new_bigrams()
Generates a table of _bigrams_, a pandas __DataFrame__ from a table of job profiles _profiles_ using scikit-learn class __CountVectorizer__

First a new field is added _deranked_title_ by cleaning up the _position_title_ from the _profiles_ table using [.add_clean_deranked_titles()](https://github.com/taylorhickem/jobsearch/wiki/text.py/#add_clean_deranked_titles)
```
def get_new_bigrams(profiles,export=False):
    profiles = add_clean_deranked_titles(profiles)
    ...
    return bigrams
```
The list of bigrams _features_names_ and the feature matrix _X_v_ are generated from the _profiles.deranked_title_ field using [.get_bigram_matrix()](https://github.com/taylorhickem/jobsearch/wiki/text.py/#get_bigram_matrix)
```
    ...
    feature_names, X_v = get_bigram_matrix(profiles.deranked_title)
    ...
```
the _X_v_ feature matrix is used to get the count frequency and store into _feature_counts_.  The _bigrams_ table is created as a __DataFrame__ with two fields : 'feature_names' and 'feature_counts'. The table is sorted by count frequency with the largest occuring tags at the top.
```
    ...
    feature_counts = [np.sum(X_v[:, x]) / len(profiles) for x in range(len(feature_names))]
    bigrams = pd.DataFrame({'tag': feature_names, 'count': feature_counts})
    bigrams.sort_values('count', ascending=False, inplace=True)
```
At the end there is an option to export to csv for manual review. The tags are not automatically updated to the ghsheet and if no further action is taken there are no net changes to the application.
```
    ...
    if export:
        bigrams.to_csv('bigrams.csv',index=False)
    return bigrams
```

### .get_bigram_matrix()
Uses scikit-learn __CountVectorizer__ to generate a sparse bigram matrix _X_v_ and a list of the bigrams in _feature_names_. _X_v_ is an NxM sparse matrix with N string rows corresponding to _titles_ and M columns of the bigrams and each cell _i,j_ is the count of the number of occurrences of bigram _j_ for string _i_.  

```
def get_bigram_matrix(titles):
    vect = CountVectorizer(min_df=5, ngram_range=(2, 2), analyzer='word').fit(titles)
    feature_names = np.array(vect.get_feature_names())
    X_v = vect.transform(titles)
    return (feature_names, X_v)
```

### .cleanup()
Produces new field ‘clean title’ from raw field ‘position_title’ first by dropping all non-alphabet charcters (punctuation, numbers..) change to all lower case and trimming extra padding

```
def cleanup(strValue):
    # keep only alphabet characters
    letterStr = re.sub('[^a-zA-Z ]+','',strValue)
    # lower case only
    lowerStr = letterStr.lower()
    # remove ampersand &
    noamp = remove_ampersand(lowerStr)
    # remove extra spaces on ends (not inbetween)
    trimmed = noamp.strip()
    return trimmed
```
### .remove_ampersand()
removes the ampersand symbol & and the residual 'amp' that results from the conversion process and replaces it with 'and'. Special cases of known acronyms are manually converted M&E (mechanical and electrical), R&D (research and development) and O&G (oil and gas)

```
def remove_ampersand(strValue):
    strValue = strValue.replace('mampe','me') #mechanical and electrical
    strValue = strValue.replace('rampd','rd') #research and development
    strValue = strValue.replace('oampg','og') #oil and gas
    strValue = strValue = re.sub(' (amp)|(amp) ',' and ',strValue)
    trimmed = strValue.strip()
    return trimmed
```
### .push_tag_gsheet_to_sql()
synchronizes the gsheet and the sql tag libraries by pushing the gsheet version to the sql tables

```
def push_tag_gsheets_to_sql(skip=[]):
    for tag_type in tag_sheets:
        if not tag_type in skip:
            db.update_table(tag_sheets[tag_type]['data'],
                            tag_tbls[tag_type]['name'],append=False)
```


