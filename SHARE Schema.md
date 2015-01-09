Current Metadata Schema
-----

##### Here is the current state of our schema for resources consumed for SHARE - this schema will be updated as the SHARE service matures. (Note: "String," below, refers to a unicode object.)

##### The schema is broken into two parts - 
* one containing the items collected directly from the source, that will be relevant to consumers of the notification service
* one listing mostly internal notification service identifiers. 

-----
Items collected directly from the source
* **title**- string representing title of the resource
* **contributors** - a list of dictionaries containing prefix, given, middle, family, suffix, email, and ORCID of contributors.
* **id** - a dictionary of unique IDs given to the resource based on the particular publication we’re accessing. Should include an entry for a URL that links to the original resource, a DOI, and a service-specific ID 
* **properties** - a dictionary containing other metadata elements provided by the source API.  Can include grant information, figures, publisher information, etc. Not all resources will have this information. 
* **description** - an abstract or general description of the resource
* **tags** - a list of tags or keywords identified in the resource itself, normalized to be all lower case
* **source** - a string identifying where the resource came from
* **dateCreated** - string indicating when the resource was first created or published, in ISO 8601 format
* **dateUpdated** - string indicating when the resource was last updated in the home repository, in ISO 8601 format


Items added for internal processing
* **timestamps** - These ISO formatted timestamps are added by scrAPI after the document has been processed
* **raw** - The location of the raw document (xml or json)
* **attached** - Indicates relations to nodes and other pieces of metadata - for internal OSF use
 * **nid** - node attached to
 * **pid** - project attached to
 * **pmid** - the "parent" event
 * **cmids** - the "children" of this event
* **collisionCategory** - added for rough proximity to original publication - internal use
* **meta** - internal event processing
 * **docHash** - the md5 of the raw document
 * **uid** - a list of unique identifies for the given event
* **_id** - The primary key of the mongo object  - for internal use
* **isResource** - Indicates whether the data is a resource or not - for internal use
* **links** -  used in resources, a list of dictionaries containing URIs from any provider that provided information used to create this aggregate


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
    "properties": { 
        "figures": ["http://www.plosone.org/article/image.png"], 
    }, 
    "description": "This study seeks to understand how humans impact
        the dietary patterns of eight free-ranging vervet monkey 
        (Chlorocebus pygerythrus) groups in South Africa using stable
        isotope analysis.",
    "tags": [
        "behavior",
        "genetics"
    ],
    "source": "plos", 
    "dateCreated": "2014-05-30T17:05:48+00:00",
    "dateUpdated": "2014-05-30T17:05:48+00:00",
    "timestamps": {
        "consumeFinished": "2014-08-11T23:59:44.056946",
        "consumeStarted": "2014-08-11T23:59:11.486049",
        "consumeTaskCreated": "2014-08-11T23:59:00.067421",
        "normalizeFinished": "2014-08-12T00:00:41.467586",
        "normalizeStarted": "2014-08-12T00:00:41.466047",
        "normalizeTaskCreated": "2014-08-12T00:00:18.118839"
    },
    "raw": "http://173.255.232.219/archive/pubmed/b2FpOnB1Ym1lZGNlbnRyYWwubmloLmdvdjo0Mjc3MzIw/2014-1231T00:01:17.449590/raw.xml",
    "meta": {
        "docHash": "21b951f3ee32e442fd79ff30f4041510",
        "uids": [
            "5f32d712321186e45b3cc3bdf2d389e9",
            "ec7bfe7d27c7bd686e2b485c86acfe69",
            "101002ijc290625f32d712321186e45b3cc3bdf2d389e9",
            "oaipubmedcentralnihgov4277320"
        ]
    },
    "_id": "54a342e7b5e9d743536f0da7",
    "attached": {
        "pmid": "54a342e6b5e9d743536f0da5"
    }
}
```
