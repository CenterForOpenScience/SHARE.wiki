Creating a custom harvester using scrAPI tools
===========

Many harvesters for the SHARE project are written for providers with an OAI-PMH endpoint, and can be written very quickly by creating an instance of an oai harvester class. However, many other providers have a custom data output that requires a bit more of a custom implementation. 

Here's how to create a custom harvester using tools provided within [scrapi](https://github.com/fabianvf/scrapi).  For more information about scrapi, see the [GitHub repo](https://github.com/fabianvf/scrapi). 

To create a harvester, first fork the [scrapi repo](https://github.com/fabianvf/scrapi). You'll add your new harvester in the [harvesters folder](https://github.com/fabianvf/scrapi/tree/develop/scrapi/harvesters). 

For more information about building a harvester, see the [SHARE OSF Wiki](https://osf.io/wur56/wiki/Creating%20a%20Harvester/).