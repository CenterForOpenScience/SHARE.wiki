[PubSubHubbub](https://pubsubhubbub.appspot.com) is a [spec](https://pubsubhubbub.googlecode.com/git/pubsubhubbub-core-0.4.html) created by Google to create an open, simple, web-scale and decentralized pubsub protocol. At heart, it is a way for you to learn that something has changed on a webpage you care about. In the case of the SHARE Notification Service, it can be used to alert subscribers to the fact that the feed of notifications has been updated with new notices.

Right now, the PubSubHubbub feed is really just a reflection of the experimental RSS feed, but it may become more than that in the future.

You can [create a new PubSubHubbub subscription](https://pubsubhubbub.appspot.com/subscribe) using the [RSS feed](https://share-dev.osf.io/api/v1/app/6qajn/rss/) as its source. For example, here is are the [topic details](https://pubsubhubbub.appspot.com/topic-details?hub.url=https%3A%2F%2Fshare-dev.osf.io%2Fapi%2Fv1%2Fapp%2F6qajn%2Frss%2F) of just such a subscription.
