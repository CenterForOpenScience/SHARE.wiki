The [scrAPI rss feed](http://173.255.232.219/rss) is a layer on top of the existing search api. It takes a query url parameter, and returns an rss feed with the results of that query. The query syntax is as follows:

```
/rss/?q=list;of;query;terms;separated;by;semicolons
```
You can also specify the field you would like to search, by adding the prefix of ```field:``` to the query, like so:

```
/rss/?q=source:list;tags:of
```

The choices of field are documented in the [metadata schema wiki page](https://github.com/CenterForOpenScience/SHARE/wiki/Current-SHARE-schema)
