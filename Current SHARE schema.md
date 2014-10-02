Current Metadata Schema
-----

Here is the current state of our schema for resources consumed for SHARE - this schema
will be updated as the SHARE service matures. 

* **title**- string representing title of the resource
* **contributors** - a list of dictionaries containing prefix, middle, family, suffix, and ORCID of contributors.
* **id** - a dictionary of unique IDs given to the resource based on the particular publication we’re accessing. Should include an entry for a URL that links right to the original resource, a DOI, and a service specific ID 
* **properties** - a dictionary containing elements of the resource itself, sometimes within lists.  Can include grant information, figures, PDFs, or any other study data made readily available by the source API. Not all resources will have this information. 
* **description** - an abstract or general description of the resource
* **tags** - a list of tags or keywords identified in the resource itself, normalized to be all lower case
* **source** - a string identifying where the resource came from
* **timestamp** - string indicating when the resource was accessed by scrAPI using the format YYYY-MM-DD h : m : s in iso format
* **dateCreated** - string indicating when the resource was first created or published using the format YYYY-MM-DD in iso format
* **dateUpdated** - string indicating when the resource was last updated in the home repository using the format YYYY-MM-DD in iso format

Example:

```json
{
    "title": "PLOS ONE: Using Stable Carbon and Nitrogen Isotope Compositions",
    "contributors": [
        {
            "prefix": "Mr",
            "given": "Dustin",
            "middle": "G",
            "family": "Runnels",
            "suffix": "II",
            "email": "dustin.runnels@email.uni.edu",
            "ORCID": "add-ORCID-here"
            }
        }, 
    ], 
    "id": {
        "url": "http://www.plosone.org/article/info%3Adoi%2F10.1371%2Fjournal.pone.0100758", 
        "doi": "10.1371/journal.pone.0100758", 
        "serviceID": "10.1371/journal.pone.0100758"
    },
    "properties": {
        "PDF": "http://dx.plos.org/10.1371/journal.pone.0100758.pdf", 
        "figures": ["http://www.plosone.org/article/fetchObject.action?uri=info:doi/10.1371/journal.pone.0100758.g001&representation=PNG_M"], 
        }, 
    "description": "This study seeks to understand how humans impact the dietary patterns of eight free-ranging vervet monkey (Chlorocebus pygerythrus) groups in South Africa using stable isotope analysis.", 
    "tags": [
        "behavior",
        "genetics"
    ],
    "source": "plos", 
    "timestamp": "2014-07-11T10:31:33.168456", 
    "dateCreated": "2014-05-30T17:05:48+00:00",
    "dateUpdated": "2014-05-30T17:05:48+00:00"
}
```
