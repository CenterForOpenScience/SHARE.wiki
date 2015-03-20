### Note: The current SHARE API endpoint is currently under heavy development. Check back here for more updates as we approach the public beta release.

Soon, you'll be able to query the json feed using any valid [Lucene query syntax](http://lucene.apache.org/core/2_9_4/queryparsersyntax.html).  You can query by any field in the [metadata schema](https://github.com/CenterForOpenScience/SHARE/wiki/SHARE-schema), by date ranges (using [solr date formats](https://docs.lucidworks.com/display/lweug/Solr+Date+Format)), by keywords, or any combination of the above. 

Here are some examples of valid queries: 

- [?q=open AND science AND source:scitech](https://osf.io/api/v1/share?q=open AND science AND source:scitech)

- [?q=tags:frogs](https://osf.io/api/v1/share?q=tags:frogs)

- [?q=dateUpdated:[2014-10-01 TO 2014-10-10]](https://.osf.io/api/v1/share?q=dateUpdated:[2014-10-01T00:00:00Z TO 2014-10-10T00:00:59Z])

Even more flexibility is available via the elasticsearch query dsl, see more on our page about [consuming the NS with curl](https://github.com/CenterForOpenScience/SHARE/wiki/Consuming-with-Curl).

Access the raw elasticsearch results by adding the keyword [raw=True](https://osf.io/api/v1/share/?raw=True)