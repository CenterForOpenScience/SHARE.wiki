===========
Creating a consumer
===========

Consumers for the SHARE project use a variety of different tools to consume information from various APIs and output that information in one normalized format, in part using [scrapi-tools](https://github.com/fabianvf/scrapi-tools).  For more information about scrapi-tools, see its [wiki page](https://github.com/CenterForOpenScience/SHARE/wiki/About-scrAPI-tools). 

Here's what a typical consumer looks like: 

consumer.py
-----
```python
#!/usr/bin/env python

from scrapi_tools import lint
from scrapi_tool.document import RawDocument, NormalizedDocument

NAME = 'name_of_your_source'

def consume(days_back=1):
    results = # Get results from your service
    for record in records:
        results_list.append(RawDocument({
                        'doc': result,
                        'source': NAME,
                        'doc_id': id,
                        'filetype': 'xml'
                    }))
    return results_list  # a list of raw documents


def normalize(raw_doc, timestamp):
    doc_attributes = # get stuff from raw_doc

    normalized_dict = {
            'title': title,
            'contributors': contributor_list,
            'properties': {},
            'description': description,
            'meta': {},
            'id': ids,
            'tags': tags,
            'source': NAME,
            'date_created': date_created,
            'timestamp': str(timestamp)
    }

    return NormalizedDocument(normalized_dict)

if __name__ == '__main__':
    lint(consume, normalize) 
```

__scrapi-tools__  
Before you can import the scrapi-tools objects, you'll need to install them first. You can do from the pip-installable scrapi-tools library so with pip, using `pip install git+http://github.com/fabianvf/scrapi-tools.git`.

__consume()__  
The consume function will take an optional argument of the number of days back you'd like your consumer to run. We built this in so that the consumer could be run with different frequencies going further back if need be. 

Your consume function should return a list of RawDocument objects, which consist of the individual result, the source name, a unique doc id, and the filetype. 


__normalize()__  
Your normalize function will be passed a raw document, along with a timestamp from when the file was actually consumed. 

Your normalize function should return a NormalizedDocument, that should be passed a dictionary with fields that conform to [the scrAPI schema](https://github.com/CenterForOpenScience/SHARE/wiki/Current-SHARE-schema). 

__lint()__  
The lint function will check the output of your consume and normalize functions,
ensuring that they are outputting documents of the correct type, in a format that conforms to the current version of the scrAPI schema. Please run lint on your consumer before submitting a pull request to scrapi. Lint will return with error messages letting you know what parts of your consumer should be altered. If everything looks good with your consumer output, the lint function will let you know! 

__init__.py
-----  
Along with your main consumer.py python script, you should also include an __init__.py file with the following information. 

__\_\_init\_\_.py__  
```python
from scrapi_tools import registry
from consumer import NAME, consume, normalize

registry.register(NAME, consume, normalize)

```

config.yml
-----
Along with your consumer, you should also include a yaml configuration file. For now, this file should include the days you'd like your scraper to run, along with the hour and minute it should run. It should also include the name of the scraper (the way you'd like it to appear in scrAPI search results), the github url where your scraper lives, and the file format for your raw docs. 

```yml
---

days: 'mon-fri'
hour: 13
minute: 45

directory: 'ClinicalTrials'

name: 'Clinical Trials Registry'

git-url: 'https://github.com/erinspace/ClinicalTrials-consumer.git'

file-format: '.xml'

...
```

requirements.txt
-----
The final piece of your consumer should be a requirements.txt file, containing the python libraries needed to run your consumer. It should also include an entry for installing the scrapi tools from the git repo! You can make your requirements.txt file from within a virtual environment for your consumer with `pip freeze > requirements.txt`.  Make sure to change the entry for scrapi-tools to `git+http://github.com/fabianvf/scrapi-tools`. 

```txt
lxml==3.3.5
requests==2.3.0
git+http://github.com/fabianvf/scrapi-tools.git
wsgiref==0.1.2
```