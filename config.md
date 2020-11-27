## module
[database.py](https://github.com/taylorhickem/jobsearch/wiki/database.py)

## description
config settings for search and for the google spreadsheet are stored in local json files.  The search config json is updated from the parameters on the 'config' tab in the gsheet.

## dependancies
```
import json
```

## files
1. search : [search_config.json](https://github.com/taylorhickem/jobsearch/wiki/config#search_configjson)
2. gsheet : [gsheet_config.json](https://github.com/taylorhickem/jobsearch/wiki/config#gsheet_configjson)

## static variables
1. [CONFIG_FILES](https://github.com/taylorhickem/jobsearch/wiki/config#config_files): dictionary {} the json data and filename
2. [GSHEET_CONFIG](https://github.com/taylorhickem/jobsearch/wiki/config#gsheet_config.json): dictionary {} runtime version of the _gsheet_config_ json 

## CONFIG_FILES
The _CONFIG_FILES_ dictionary {} stores a runtime copy of the jsons

```
CONFIG_FILES = {'search':{'filename':'search_config.json',
                          'data':None},
                'gsheet':{'filename':'gsheet_config.json',
                          'data':None},
                }
```

## search_config.json

```
{
  "search": {
    "salary_min": 6000, 
    "keywords": [
      "Consulting", "Engineering", "Professional Services", 
      "Science", "Environment", "Information Technology", 
      "Manufacturing"
    ]
  }, 
  "match": {
    "match_score_min": 0.5
    "age_weeks": 3
  }
}
```

## gsheet_config.json
```
{
  "wkbid": ... ,
  "openings": {
    "data":"openings!A2:H",
    "header":"openings!A1:H1"
  },
  "screened": {
    "data":"screened!A2:M",
    "header":"screened!A1:M1"
  },
  "title_tags": {
    "data":"title_tags!A2:D",
    "header":"title_tags!A1:D1",
    "data_types": {
      "tag":"str",
      "industry":"str",
      "count":"float",
      "score":"int"
    }
  },
  "junk_tags": {
    "data":"junk_tags!A2:A",
    "header":"junk_tags!A1"
  },
  "rank_tags": {
    "data":"rank_tags!A2:B",
    "header":"rank_tags!A1:B1",
    "data_types": {
      "tag":"str",
      "weight_score":"float"
    }
  },
  "industries": {
    "data":"industries!A2:B",
    "header":"industries!A1:B1",
    "data_types": {
      "industry_classification":"str",
      "match":"int"
    }
  },
  "config": {
    "data":"config!A2:C",
    "header":"config!A1:C1"
  }
}
```

## load_config_files()
For each of the config files listed in [CONFIG_FILES](https://github.com/taylorhickem/jobsearch/wiki/config#config_files) dictionary, they are loaded using _json.load()_ and stored into the _data_ field for that json in to the dictionary.

```
def load_config_files():
    global GSHEET_CONFIG
    for f in CONFIG_FILES:
        with open(CONFIG_FILES[f]['filename']) as config_file:
            CONFIG_FILES[f]['data'] = json.load(config_file)
    GSHEET_CONFIG = CONFIG_FILES['gsheet']['data'].copy()
```

## update_config()
the search config file is loaded into [CONFIG_FILES](https://github.com/taylorhickem/jobsearch/wiki/config#config_files) and then the local json file is updated.

```
def update_config():
    cfg = get_search_config()
    with open(CONFIG_FILES['search']['filename'], 'w') as f:
        json.dump(cfg, f)
    ...
```
at the end _load_config_files() is rerun to ensure the sync is complete.
```
    ...
    load_config_files()
```

## get_search_config()
the search config information is pulled from the ghseet and updates the local json file.

first a blank dictionary _cfg_ is declared with the fields setup exactly as it is setup in the json file
```
def get_search_config():
    ...
    cfg = {
           ...
    }
    ...
    return cfg
```
the parameters are imported to  _params_ from the gsheet using [get_sheet()](https://github.com/taylorhickem/jobsearch/wiki/.post_jobs_to_gsheet()).
```
    ...
    params = get_sheet('config')
    ...
```
the parameters in _params_ are loaded into _cnf_ parameter-by-parameter in two for loops by group and by parameter name
```
    ...
    for grp in cfg:
        for p in cfg[grp]:
            cfg[grp][p] = params[(params['group']==grp) & (params['parameter']==p)]['value'].iloc[0]
    ...
```
the parameters from gsheet are imported as string, so each of the fields is converted to native data type - int, float. The keywords is converted from a string to a list using the comma "," delimiter.
```
    ...
    cfg['search']['salary_min'] = int(cfg['search']['salary_min'])
    cfg['search']['keywords'] = cfg['search']['keywords'].split(', ')
    cfg['match']['match_score_min'] = float(cfg['match']['match_score_min'])
    cfg['match']['age_weeks'] = int(cfg['match']['age_weeks'])
    return cfg
```
