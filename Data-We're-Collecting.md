For every provider, there are a few sources of essential data that are important in notifications. Here is a quick reference to what we are pulling from each source for each of these pieces of data.

---

## Providers with Custom APIs

### URL

source | what we collect | other fields | notes
-------|-----------------|--------------|------
crossref | ```record['URL']``` |  | 
DOEpages | ```<dcq:identifier-citation>``` |
DataOne | ```<str name="dataUrl">``` | ```<str name="id">, <str name="identifier">, <str name="sku">, <arr name="documents">, <str name="fileID">``` | 
figshare | ```record['url']``` | ```record['doi'], record['links']``` | not every entry has links
PLOS | ```<str name="id">``` |  | doi used to format URL
scitech | ```<dcq:identifier-citation>``` | ```<dcq:identifier-purl type="application/pdf">, <dcq:identifier-purl type="application/msword">```


### Service ID
source | what we collect | other ids | notes
-------|-----------------|-----------|-------
crossref | ```record['DOI']``` | ```record['URL']``` | no crossref-unique ID
DOEpages | ```<dc:ostiId>``` | |
DataOne  | ```<str name="id">``` |  | id is a doi in full url format
figshare | ```record['article_id']``` | ```record['DOI']``` | ```<str name="identifier">```
PLOS | ```<str name="id">``` | ```<str name="eissn">``` | 
scitech | ```<dc:ostiId>``` | ```<dc:doi>, <dc:identifier>, <dc:identifierReport>, <dcq:identifierDOEcontract>, <dc:identifierOther>, <dcq:identifier-citation>``` | DOIs not consistent, identifiers sometimes have legacy IDs


### Date
source | what we collect | other dates | notes
-------|-----------------|-------------|-------
crossref | ```record['issued']['date-parts']``` | ```record['deposited']['date-parts']``` | there's also a timestamp
DOEpages | ```<dc:dateEntry>``` | ```<dc:date>``` |
DataOne  | ```<date name="dateModified">``` | ```<date name="datePublished">, <date name="dateUploaded">, <date name="pubDate">, <date name="updateDate">, <arr name="replicaVerifiedDate">``` |
figshare | ```record['modified_date']``` | ```record['published_date']```|
PLOS | ```<date name="publication_date">``` |  | 
scitech | ```<dc:dateEntry>``` | ```<dc:date>``` | 

---

## Providers with OAI-PMH data
All providers that have an OAI-PMH feed are currently being harvested using our [OAI-PMH harvester base classes](). So, the locations of these collected items are common among all OAI-PMH providers. Unless specified in the header, all locations are within the body of each record.

### URL

 what we collect | other fields | notes
-----------------|--------------|------
record['URL'] | ```<identifier>``` | many IDs, including some PDFs


### Service ID
what we collect | other ids | notes
----------------|-----------|-------
```<header><identifier>``` | ```<identifier>``` | many identifiers possible in each record


### Date
what we collect | other dates | notes
----------------|-------------|-------
```<header><datestamp>``` | ```<date>``` | Many sources have many "date" fields per record
