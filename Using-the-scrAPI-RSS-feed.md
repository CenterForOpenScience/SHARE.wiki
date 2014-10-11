The [scrAPI rss feed](https://66.175.211.190/api/v1/app/6qajn/rss/) is a layer on top of the existing search api. It takes a query url parameter, and returns an rss feed with the results of that query. The query syntax is as follows:

```
/rss/?q=query_term
```
You can also specify the field you would like to search, by adding the prefix of ```field:``` to the query, like so:

```
/rss/?q=source:plos
```

The choices of field are documented in the [metadata schema wiki page](https://github.com/CenterForOpenScience/SHARE/wiki/Current-SHARE-schema)
