## description
module for text analysis of job profile information.

## private variables
* jobs {} dictionary that includes two pandas DataFrames 
      (1) 'data' : input list of jobs
      (2) 'titles' : list of jobs with new fields added
* tags DataFrame of pre-defined keyword tags with their properties
* score_key {} nested dictionary version of tags for easy reference of score for a (tag type, tag label) pair
* match DataFrame of clean_title, match_auto and match_man. equivalent to the sqlite db version

## reports
* job title report : cleans up position title, extracts keyword tags and scores the title from the tags

## functions

### load_jobs()
Loads the jobs table, if none passed then loads from csv

### load_tags()
Loads the tags table, must pass as a DataFrame. Creates score_key

### run_jobtitle_report()
Runs cleanup_job_titles() and extract_classify_titles() and exports 'titles' to csv

### cleanup_job_titles()
Cleans up title by using DataFrame.apply() and custom function cleanup(). ‘clean title’ result is added to ‘titles’ table

code

```
    titledata = pd.DataFrame({'clean title': jobs['data'].apply(
        lambda x: cleanup(x['position_title']), axis=1),
        'jobid':jobs['data']['jobid'],
        'posted_date':jobs['data']['posted_date'],
        'salaryHigh':jobs['data']['salaryHigh']})
    jobs['titles'] = titledata
```

### cleanup()
Produces new field ‘clean title’ from raw field ‘position_title’ first by dropping parenthesis [ ( using drop_paren() all lower case, trimming extra padding, and removing punctuation

code

```
def cleanup(strValue):
    noparen = drop_paren(strValue,'(')
    noparen = drop_paren(noparen,'[')
    trimmed = noparen.strip()
    cleanStr = trimmed.lower()
    puncTags = list(string.punctuation)
    for tag in puncTags:
        cleanStr = cleanStr.replace(tag,'')
    return cleanStr
```

### drop_paren()
drops parenthesis using regular expression

code

```
def drop_paren(strValue,parentag='('):
    noparen = strValue
    retag = r''
    if parentag == '(':
        retag = r'\(([^\)]+)\)'
    elif parentag == '[':
        retag = r'\[(.*?)\]'
    parentk = re.search(retag,strValue)
    if not parentk is None:
        parentk = parentk[0]
        noparen = strValue.replace(parentk,'')
    return noparen
```

### extract_classify_titles()
Extracts tags as tagHashes and calculates score from ‘clean title. New fields are added to ‘titles’ table for the different tag categories - field, generic, rank, location and also ‘match_score’.  Implements classify_title() using DataFrame.map(function) on field ‘clean title’

code 

```
def extract_classify_titles():
    global jobs
    titledata = jobs['titles']
    titledata['match_auto'], \
    titledata['residual'], titledata['generic'], titledata['modifier'], \
        titledata['field'], titledata['location'], titledata['rank']= \
        zip(*titledata['clean title'].map(classify_title))
    jobs['titles'] = titledata.copy()
```

### extract_tag_from_title()
Applies extractTags() recursively for each tag type and returns the shrinking residual, so the order of the tag types matters  

code 

```
    ...
    for tagList in [generic_titles, modifiers, fields, locations, ranks]:
        residual, tagHash = extractTags(residual,tagList)
        tagHashes.append(tagHash.strip())
    ...
```

### extractTags()
Extracts predefined keywords in ‘tags’ and groups into tag types. When multiple tags are found for the same title and tag type, they are combined with the colon delimiter ‘:’ into a hash ‘tag1:tag2:...’ The residual is the resulting string after extracting all of the tags. The list of tagHashes for each tag type are returned along with the residual

code

```
    ...
    extracted = [x.strip() for x in tagList if x in rawStr]
    residual = rawStr
    if len(extracted)>0:
        for tag in extracted:
            residual = residual.replace(tag,'')
    if tagsAsHash:
        hashStr = ':'.join(extracted)
        return residual, hashStr
    else:
        return residual, extracted
    ...
```

### classify_title()
Extracts tags from ‘clean title’ and then scores the title.  Applies extract_tag_from_title() and uses the output tagHashes to score the title using score_title. The residual, extracted tagHashes and score are all returned as a tuple output

code

```
def classify_title(titleStr):
    residual, tagHashes = extract_tags_from_title(titleStr)
    generic = tagHashes[0]; modify = tagHashes[1]; field = tagHashes[2]
    location = tagHashes[3] ; rank = tagHashes[4]
    match_score = score_title(dict(zip(['generic','modifier','field','location','rank'],tagHashes)))
    return match_score, residual.strip(), generic, modify, field, location, rank
```

### score_title()
Uses score_key to assign a score based on lookup from the tags table.  For each job title with multiple scores, the logic is first if there is ANY reject (-1) then the score is reject, and then else if there is ANY match (+1) then the score is match. Otherwise the score is ‘None’ 

code

```
    ...
    def hash_scores(tag_type,tagHash):
        tags = tagHash.split(':')
        tag_scores = [None if tg == '' else score_key[tag_type][tg] for tg in tags]
        return tag_scores

    scores = [s for tt in tagHashes for s in hash_scores(tt,tagHashes[tt])]
    match_score = None
    if -1 in scores:
        match_score = -1
    elif 1 in scores:
        match_score = 1
    ...
```
