#### Pre-alpha SHARE Metadata Schema

* **title**- string representing title of the resource
* **contributors** - a list of dictionaries containing prefix, given, middle, family, suffix, email, and ORCID of contributors.
* **id** - a dictionary of unique IDs given to the resource based on the particular publication we’re accessing. Should include an entry for a URL that links to the original resource, a DOI, and a service-specific ID 
* **description** - an abstract or general description of the resource
* **tags** - a list of tags or keywords identified in the resource itself, normalized to be all lower case
* **source** - a string identifying where the resource came from
* **dateUpdated** - string indicating when the resource was last updated in the home repository, in ISO 8601 format


Example:

```json
{
    "title": "PLOS ONE: Using Ring Stable Carbon in Gold Isotopes",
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
    ],
    "id": {
        "url": "http://www.plosone.org/article", 
        "doi": "10.1371/doi", 
        "serviceID": "10.1371/doi"
    },
    "tags": [
        "behavior",
        "genetics"
    ],
    "source": "plos", 
    "dateUpdated": "2014-05-30T17:05:48+00:00"
```
    },
    "_id": "54a342e7b5e9d743536f0da7",
    "attached": {
        "pmid": "54a342e6b5e9d743536f0da5"
    }
}
```
