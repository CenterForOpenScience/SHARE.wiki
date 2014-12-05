[ResourceSync](http://www.openarchives.org/rs/1.0/resourcesync) is specification adopted by [NISO](http://www.niso.org/apps/group_public/project/details.php?project_id=101) which describes a synchronization framework for the web consisting of various capabilities that allow third-party systems to remain synchronized with a server's evolving resources. In the case of the SHARE Notification Service, the server's resources are the resource release event reports and the synchronization framework is used to provide notifications of new reports.

ResourceSync specifies that a source (SHARE in this case) provide [capability list](https://share-dev.osf.io/api/v1/app/6qajn/resync/capabilitylist/) (an XML representation of the kinds of things this server can do with regard to the ResourceSync spec), a [resource list](https://share-dev.osf.io/api/v1/app/6qajn/resync/resourcelist/) (an XML list of the resources available from the server, or in our case, the research release event reports), and a [change list](https://share-dev.osf.io/api/v1/app/6qajn/resync/changelist/) (an XML list of the changes to those resources). You can follow those links to see these lists for SHARE.

### Desgin

One can visit one of 3 resourcesync endpoints - 

- https://share-dev.osf.io/api/v1/app/6qajn/resync/resourcelist/
- https://share-dev.osf.io/api/v1/app/6qajn/resync/changelist/
- https://share-dev.osf.io/api/v1/app/6qajn/resync/capabilitylist/

This is modeled on Arxiv’s resourcesync implementation, with the same endpoints: 
- http://resync.library.cornell.edu/arxiv-all/resourcelist.xml
- http://resync.library.cornell.edu/arxiv-all/changelist.xml
- http://resync.library.cornell.edu/arxiv-all/capabilitylist.xml

Detailed information here: 
- http://resync.library.cornell.edu/

These endpoints are generated using the resync library: 
- https://github.com/resync/resync

### The Code

In the code…
All of these are generated in the OSF via an elasticsearch query
routes are in : 
- [osf/website/addons/app/routes.py](https://github.com/chrisseto/osf.io/blob/feature/modular-metadata/website/addons/app/routes.py#L83)

Generated in: 
- [/website/addons/app/views/crud/__init__.py](https://github.com/chrisseto/osf.io/blob/feature/modular-metadata/website/addons/app/views/crud/__init__.py#L172)
