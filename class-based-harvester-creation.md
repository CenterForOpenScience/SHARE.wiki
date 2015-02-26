# Making a class based harvester
----

If you're creating a harvester for a service that uses OAI-PMH, you can create a harvester using scrapi classes that will harvest data and send normalized data through the SHARE pipeline. 

Your harvester will live in the [scrapi harvesters directory](https://github.com/fabianvf/scrapi/tree/develop/scrapi/consumers) along with the other harvesters.

This class based harvester will make calls to the specified OAI PMH service using the ListRecords verb  and the oai_dc namespace, with a date range of one day in the past.

You can find the base class definition for the OAI PMH class in the scrapi code, [available here](https://github.com/fabianvf/scrapi/blob/develop/scrapi/base/__init__.py). 

To create a class-based harvester, follow these steps: 

1. Fork the [scrapi](https://github.com/fabianvf/scrapi/) repo, and create your own harvester in a folder with the same name under the [scrapi/consumers directory](https://github.com/fabianvf/scrapi/tree/develop/scrapi/consumers).

2. Within your new harvester folder, create a file named ```__init__.py``` where you will create an instance of the harvester class. 

    Your ```__init__.py``` will have 3 main parts:   
    -  The imports section at the top, where you'll import the base OAI harvester class  
    -  Your instance of the harvester class, with some key areas defined:  
        + the name of your provider (as it will show up in the source field)  
        + the base url where you will make your OAI requests. Should include everything before the ? in the request url  
        + the property list - a list of everything that does not match items in the main outer schema. 
        + a list of "approved sets" - if your provider has a certain set of items with a particular "setSpec" entry that should make their way into the notification service, list the approved "setSpec" items here. Only those entries that are in the approved setSpec list will be normalized and set to the notification Service. 
        + timeout - time in seconds to wait between subsequent requests to gather resources.
        + timezone_granularity - how much time detail to include in the OAI request. Setting timezone_granularity to True will add 'T00:00:00Z' to the date request.
    - The consume and normalize function definitions. These will be very simple, and will consist of your class object and their harvest and normalize functions.  

    Here's an example of what your ```__init__.py``` file might look like: 

    ```python
    from __future__ import unicode_literals

    from scrapi.base import OAIHarvester


    calpoly = OAIHarvester(
        name='calpoly',
        base_url='http://digitalcommons.calpoly.edu/do/oai/',
        property_list=['type', 'source', 'publisher', 'format', 'date'],
        timezone_granularity = True,
        timeout = 5,
        approved_sets=[
            'csusymp2009',
            'acct_fac',
            'aerosp',
            'aero_fac',
        ]
    )

    consume = calpoly.harvest
    normalize = calpoly.normalize
    ```

3. Create the configuration file for your harvester inside the [consumer manifests](https://github.com/fabianvf/scrapi/tree/develop/scrapi/settings/consumerManifests) folder. 

    It will be a json file with a number of parameters set:  
    - days: the day range you'd like your harvester to be run
    - hour: the hour of the day to run the harvester
    - minute: the minute of the day to run the harvester
    - shortName: the name that will display as "source" in search results
    - longName: the more formal name of your source 
    - url: the location of your github repo for your harvester
    - fileFormat: the data format of your raw files - all OAIPMH records are in xml format
    - collisionCategory: for internal use, just enter 1

    ```json
    {
        "days": "mon-sun",
        "hour": "23",
        "minute": "59",
        "shortName": "calpoly",
        "longName": "Digital Commons at Cal Poly",
        "url": "https://github.com/erinspace/CalPoly.git",
        "fileFormat": "xml",
        "collisionCategory": 1
    }
    ```

5. Create a pull request to add your new harvester and configuration file to the [scrapi](https://github.com/fabianvf/scrapi/) repo
