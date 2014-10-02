===========
Creating a consumer
===========

Consumers for the SHARE project use a variety of different tools to consume information from various APIs and output that information in one normalized format, in part using tools provided within [scrapi](https://github.com/chrisseto/scrapi).  For more information about scrapi, see the [github repo](https://github.com/chrisseto/scrapi). 

Here's what a typical consumer looks like: 

consumer.py
-----
```python
#!/usr/bin/env python

from nameparser import HumanName

from dateutil.parser import *

from scrapi.linter import lint
from scrapi.linter.document import RawDocument, NormalizedDocument

NAME = 'name_of_your_source'

def consume(days_back=1):
    results = # Get results from your service
    for record in records:
        results_list.append(RawDocument({
                        'doc': result,
                        'source': NAME,
                        'docID': id,
                        'filetype': 'xml'
                    }))
    return results_list  # a list of raw documents

def get_ids(doc, raw_doc):
    service_id = raw_doc.get('docID')
    return {'serviceID': service_id, 'url': url, 'doi':doi}

def get_date_updated(doc):
    return parse(date_updated).isoformat()

def get_date_created(doc):
    return parse(date_created).isoformat()

def get_contributors(doc):
    raw_contributors = [...] # get list of contributors
    contributor_list = []
    for person in raw_contributors:
        name = HumanName(person)
        contributor = {
            'prefix': name.title,
            'given': name.first,
            'middle': name.middle,
            'family': name.last,
            'suffix': name.suffix,
            'email': '',
            'ORCID': ''
        }
        contributor_list.append(contributor)
    return contributor_list

def get_tags(doc):
    tags = [...]  # get list of tags or keywords
    return [tag.lower() for tag in tags]

def normalize(raw_doc, timestamp):
    doc = # get information from raw_doc using an xml or json parser

    normalized_dict = {
            'title': title,
            'contributors': get_contributors(doc),
            'properties': {},
            'description': description,
            'id': get_ids(doc),
            'tags': get_tags(doc),
            'source': NAME,
            'dateCreated': get_date_created(doc),
            'dateUpdated': get_date_updated(doc),
            'timestamp': str(timestamp)
    }

    return NormalizedDocument(normalized_dict)

if __name__ == '__main__':
    lint(consume, normalize) 
```

__scrapi__  
Before you can import the scrapi linter objects, you'll need to install them first. You can do from the pip-installable scrapi-tools library so with pip, using `pip install git+http://github.com/chrisseto/scrapi.git`.

__consume()__  
The consume function will take an optional argument of the number of days back you'd like your consumer to run. We built this in so that the consumer could be run with different frequencies going further back if need be. 

Your consume function should return a list of RawDocument objects, which consist of the individual result, the source name, a unique doc id, and the filetype. 

__smaller helper functions__
Each consumer will have smaller helper functions that grab different parts of the information. These functions include: 
* get_ids()
* get_date_created()
* get_date_updated()
* get_tags()
* get_contributors()
* get_properties()

__normalize()__  
Your normalize function will be passed a raw document, along with a timestamp from when the file was actually consumed. 

Your normalize function should return a NormalizedDocument, that should be passed a dictionary with fields that conform to [the scrAPI schema](https://github.com/CenterForOpenScience/SHARE/wiki/Current-SHARE-schema). 

Use the smaller helper functions to populate the dictionary that will become the normalized document. 

__lint()__  
The lint function will check the output of your consume and normalize functions,
ensuring that they are outputting documents of the correct type, in a format that conforms to the current version of the scrAPI schema. Please run lint on your consumer before submitting a pull request to scrapi. Lint will return with error messages letting you know what parts of your consumer should be altered. If everything looks good with your consumer output, the lint function will let you know! 

__init__.py
-----  
Along with your main consumer.py python script, you should also include an __init__.py file with the following information. 

__\_\_init\_\_.py__  
```python
from consumer import consume, normalize

```

config.json
-----
Along with your consumer, you should also include a json configuration file. For now, this file should include the days you'd like your scraper to run, along with the hour and minute it should run. It should also include the long name of the scraper (the way you'd like it to appear in scrAPI search results), the short name (all one word and in lowercase), the github url where your scraper lives, and the file format for your raw docs. 

```json
{
    "days": "mon-sun",
    "hour": 23,
    "minute": 59,
    "longName": "CrossRef",
    "shortName": "crossref",
    "url": "https://github.com/erinspace/CrossRef.git",
    "fileFormat": "xml"
}
```

requirements.txt
-----
You should also include a requirements.txt file, containing the python libraries needed to run your consumer. It should also include an entry for installing the scrapi tools from the git repo! You can make your requirements.txt file from within a virtual environment for your consumer with `pip freeze > requirements.txt`.  Remove the entry for scrapi, as you'll add that in the next section. 

```txt
lxml==3.4.0
requests==2.4.1
nameparser==0.3.3
python-dateutil==2.2
```

dev-requirements.txt
-----
Here, you'll include development requirements for your scraper, including scrapi linting tools. Make sure to change the entry for scrapi to `git+http://github.com/chrisseto/scrapi.git`. 

```txt
git+http://github.com/chrisseto/scrapi.git
unittest
-r requirements.txt