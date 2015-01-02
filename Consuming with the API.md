You can access the raw feed from the json api by visiting this url: 
https://share-dev.osf.io/api/v1/app/6qajn/

To query the json feed, you can use any valid [Lucene query syntax](http://lucene.apache.org/core/2_9_4/queryparsersyntax.html).  You can query by any field in the [metadata schema](https://github.com/CenterForOpenScience/SHARE/wiki/SHARE-schema), by date ranges (using [solr date formats](https://docs.lucidworks.com/display/lweug/Solr+Date+Format)), by keywords, or any combination of the above. 

Here are some examples of valid queries: 

- [?q=open AND science AND source:scitech](https://share-dev.osf.io/api/v1/app/6qajn/?q=open AND science AND source:scitech)

- [?q=tags:frogs](https://share-dev.osf.io/api/v1/app/6qajn/rss/?q=tags:frogs)

- [?q=dateUpdated:[2014-10-01 TO 2014-10-10]](https://share-dev.osf.io/api/v1/app/6qajn/?q=dateUpdated:[2014-10-01T00:00:00Z TO 2014-10-10T00:00:59Z])

Even more flexibility is available via the elasticsearch query dsl, see more on our page about [consuming the NS with curl](https://github.com/CenterForOpenScience/SHARE/wiki/Consuming-with-Curl).