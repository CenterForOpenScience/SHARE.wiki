If you want to use the data flowing out of the SHARE Notification Service we consider you a "consumer" of the service. We provide a number of ways to consume notifications:

- **[query the json API](https://github.com/CenterForOpenScience/SHARE/wiki/Consuming-with-json-API)** using date ranges, source names, and keywords, using [lucene](http://lucene.apache.org/core/2_9_4/queryparsersyntax.html) query syntax
- **[RSS and Atom](https://github.com/CenterForOpenScience/SHARE/wiki/Consuming-with-Atom-and-RSS)** provide a quick and easy ways to see what is up with the feed.
- **[PubSubHubbub](https://github.com/CenterForOpenScience/SHARE/wiki/Consuming-with-PubSubHubbub)** provides a more robust subscription to data from the service, but is a bit more complicated to set up than RSS.
- **[ResourceSync](https://github.com/CenterForOpenScience/SHARE/wiki/Consuming-with-ResourceSync)** takes advantage of an emerging archives standard to provide access to notifications. It actually uses PubSubHubbub under the covers.
- **[OSF Search](https://share-dev.osf.io/search/)** allows you to search the archive of research release event reports using the Open Science Framework's search capacity.

You may need the [list of short "provider names"](https://github.com/CenterForOpenScience/SHARE/wiki/Provider-Names) to scope these subscription methods to only notifications from particular sources.

The RSS feed is meant more as a way to explore the service than as a serious subscription tool. The remainder of these are in early stages of development. If you do end up consuming these notifications, please [let us know](mailto:efc@clst.org?subject=SHARE%20Notification%20Consumption) how it goes.