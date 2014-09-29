Current Metadata Schema
-----

Here is the current state of our schema for resources consumed for SHARE - this schema
will be updated as the SHARE service matures. 


* **contributors** - a list of dictionaries containing email, full name, and (optional) ORCIDs of contributors.
* **id** - a dictionary of unique IDs given to the resource based on the particular publication we’re accessing. Should include an entry for a URL that links right to the original resource, a DOI, and other entries as needed that include more unique IDs available in the original document. 
* **meta** -  metadata necessary for importing to the OSF (to be further clarified later...)
* **properties** - a dictionary containing elements of the resource itself, sometimes within lists.  Can include grant information, figures, PDFs, or any other study data made readily available by the source API. Not all resources will have this information. 
* **description** - an abstract or general description of the resource
* **tags** - a list of tags or keywords identified in the resource itself
* **source** - a string identifying where the resource came from
* **timestamp** - string indicating when the resource was accessed by scrAPI using the format YYYY-MM-DD h : m : s
* **date_created** - string indicating when the resource was first created or published using the format YYYY-MM-DD
* **title**- string representing title of the resource


Example from PLoS:

```json
{
    "contributors": [
        {
            "email": "jperson@example.com", 
            "full_name": "James Person",
            "ORCID": "add-orcid-here"
        }, 
    ], 
    "id": {
        "url": "http://www.plosone.org/article/info%3Adoi%2F10.1371%2Fjournal.pone.0100758", 
        "doi": "10.1371/journal.pone.0100758"
    },
    "meta": {"OSF specific metadata"}, 
    "properties": {
        "PDF": "http://dx.plos.org/10.1371/journal.pone.0100758.pdf", 
        "figures": ["http://www.plosone.org/article/fetchObject.action?uri=info:doi/10.1371/journal.pone.0100758.g001&representation=PNG_M"], 
        }, 
    "description": "This study seeks to understand how humans impact the dietary patterns of eight free-ranging vervet monkey (Chlorocebus pygerythrus) groups in South Africa using stable isotope analysis.", 
    "tags": [
        "Behavior"
    ]
    ,
    "source": "PLoS", 
    "timestamp": "2014-07-11 10:31:33.168456", 
    "date_created": "2014-07-10",
    "title": "PLOS ONE: Using Stable Carbon and Nitrogen Isotope Compositions"
}
```
