Here's a quick overview of how the parts of the SHARE notification service work together. 

![SHARE Technical Overview](https://github.com/CenterForOpenScience/SHARE/blob/master/SHARE_overview.jpg)

---

## The Code Behind the Notification Service

The SHARE Notification Service has two main hubs: scrAPI, and the OSF.

### scrAPI

ScrAPI is the "brains" of the SHARE Notification service - it coordinates all of the harvesters, makes sure that each task is run when it is scheduled to run, and stores all of the raw metadata for later use. 

All of the code for scrAPI is located in the [scrAPI github repository](https://github.com/fabianvf/scrapi). 

Once scrAPI gathers all of the metadata from each source, it then sends it to the OSF for further processing, and ultimate notification distribution. 

### The OSF

Check back here soon for more extensive documentation and links to how the SHARE notification service interacts with the OSF.

The output and outside access portions of the SHARE Notification Service works together with the [Open Science Framework](http://osf.io), and takes advantage of the robust structure, scalability, and security that the OSF offers. 

The Open Science Framework will provide the scaffolding for the many sources of output for the notification service, including the ATOM feed and JSON endpoint. While it is under active development, all of the code for the notification service is located off of the main branch.