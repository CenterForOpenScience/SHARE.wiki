# Making a class based harvester
----

If you're creating a harvester for a service that uses OAI-PMH, you can create a harvester using scrapi classes that will harvest data and send normalized data through the SHARE pipeline. 

Your harvester will live in the [scrapi harvesters directory](https://github.com/fabianvf/scrapi/tree/develop/scrapi/harvesters) along with the other harvesters.

This class based harvester will make calls to the specified OAI PMH service using the ListRecords verb  and the oai_dc namespace, with a date range of one day in the past.

You can find the base class definition for the OAI PMH class in the scrapi code, [available here](https://github.com/fabianvf/scrapi/blob/develop/scrapi/base/__init__.py). 

To create a class-based harvester, follow the detailed instructions on the [SHARE OSF Wiki](https://osf.io/wur56/wiki/Creating%20a%20Harvester/). 