# Exploring the SHARE NS with curl and underscore

### Note: This tutorial is referencing a previous version of the SHARE notification API, and will soon no longer work as expected. Please check back here soon for an updated version!

------

This tutorial explores querying the previous version of the [SHARE Notification Service] API (https://github.com/CenterForOpenScience/SHARE/wiki) (NS) and the data it offers to its consumers.

## Getting Set Up

This tutorial will use the [bash](http://www.gnu.org/software/bash/) shell (though in a simple enough way that most any Unix shell should do the trick), [curl](http://curl.haxx.se) which is available on most Unix and Mac systems, and [underscore](https://github.com/ddopson/underscore-cli) which is not very common yet and requires that [Node.js](http://nodejs.org) be installed. On most Macs this boils down to:

1. [Download and install Node.js.](http://nodejs.org/#download)
2. In a terminal window do the following to install underscore:

```
npm install -g underscore-cli
```

Once you have done this, you should be able to try the following command (the "%" is the unix prompt in a terminal window, like the one provided by the Mac Terminal program):

```
% curl -s  "https://share-dev.osf.io/api/v1/app/6qajn/" | underscore extract 'count'
331116
```

Of course, the number will be bigger since the count of records in the NS continually changes.

## A Few Basics

The NS  dataset is indexed in elasticsearch (ES) and natively ES likes talking via POST rather than GET. Also, to see the raw ES results we need to tweak our URL a bit.

First the URL. We want to talk to raw ES, so we will add a bit to the end of the URL. Since that makes it long and awkward we will put this URL in a variable for future use. Since the NS uses the Open Science Framework to handle searchers, let's call this variable OSF.

```
% OSF='https://share-dev.osf.io/api/v1/app/6qajn/?raw=True'
```

You can test this URL...

```
% curl -s $OSF | underscore extract 'took'
25
```

Just like the 'count' above, the 'took' number will change frequently, since it is a measure of how long the query took to execute on ES.

To try a real ES query, though, we have to add POST to the mix. Since ES querys are written in JSON, it can be helpful to place the JSON code in a file that is easier to read and edit. Let's put this one in a file called 'sources.json':

```
{
    "size" : 0,
    "aggs" : {
        "sources" : {
            "terms" : { 
                "field" : "source",
                "size" : 0
            }
        }
    }
}
```

Send it off to elasticsearch like this:

```
% curl -s $OSF -H "Content-Type: application/json" --data-binary @sources.json
```

ES should return a blob of JSON describing all the sources in the NS.

Let's create a bash alias to make this easier to manage in future examples:

```
% alias OSFCURL='curl -s $OSF -H "Content-Type: application/json" --data-binary'
```

Now we can simplify the submission of an elasticsearch query to OSF as so:

```
% OSFCURL @sources.json
```

And if we want the response to be extra legible we can pipe the resulting JSON to underscore:

```
% OSFCURL @sources.json | underscore pretty
```

## Getting the most recent titles from a source

To get the most recent records from a particular source, you need to know the key for that source. See the section above to learn how to find the keys of all the sources in the NS. Once you have your key, include it in a JSON query like the example here, which we will call "stcloud.json":

```
{
    "size" : 5,
    "filter" : {
        "term" : { "source" : "stcloud" }
    }
}
```

This query combined with underscore will provide you with a list of recent titles from St. Cloud State:

```
% OSFCURL @stcloud.json | underscore select .title
```

## Get the most recent item added to the NS

_Note: this does not actually return the most recent item, yet. We're working on that. This will be updated as soon as we have a way to ensure the item returned is the most recent addition to the NS._

Put the query into "recent.json":

```
{
    "size" : 1,
    "filter" : {
        "match_all" : { }
    }
}
```

Use underscore to make the result more manageable:

```
% OSFCURL @recent.json | underscore pretty
```

Actually, this case is a touch more complicated than that. At the moment we have two types of records in the NS and you are probably interested in "event" records rather than "resource" records (which are only used to document collisions in the NS). To limit our result to the most recent non-resource record, replace "recent.json" with this:

```
{
    "size" : 1,
    "filter" : {
        "missing" : { "field" : "isResource" }
    }
}
```

And run the query again:

```
% OSFCURL @recent.json | underscore pretty
```

## Learn more

You can run any elasticsearch query against the Notification Service dataset with this technique. To learn more about the queries that are possible, consult the [elasticsearch query dsl documentation](http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/query-dsl.html) and our own [NS metadata schema](https://github.com/CenterForOpenScience/SHARE/wiki/SHARE-schema).

