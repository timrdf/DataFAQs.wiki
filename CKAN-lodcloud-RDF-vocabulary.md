### What's first

* [[Getting started]]
* [[CKAN]] - walks through how to create and update dataset listings (manually and automatically).

### What we'll cover

This page outlines the metadata that the [lodcloud group](http://datahub.io/group/lodcloud) uses to describe each bubble of the [LOD Cloud diagram](http://richard.cyganiak.de/2007/10/lod/). Although this kind of metadata would be natural to describe using RDF natively, the they use CKAN to maintain the descriptions. This forces us to contort the descriptions into the attributes that CKAN uses in their dataset descriptions.

### Let's get to it

<img src="https://github.com/timrdf/DataFAQs/raw/master/doc/ckan/lodcloud/vocab/ckan-lodcloud-rdf-vocabulary.png" alt="using and RDF vocabulary to describe ckan lodcloud dataset listings and using SADI services to produce and consume them to list on ckan using the ckan api"/>

http://dsi.lod-cloud.net/ shows query of RDF describing lodcloud [[email to public-lod](http://lists.w3.org/Archives/Public/public-lod/2011Dec/0000.html)].

There's an RDFization that takes most of [2](http://www.w3.org/wiki/TaskForces/CommunityProjects/LinkingOpenData/DataSets/CKANmetainformation) into account at http://semantic.ckan.net/ [[cygri email](http://lists.w3.org/Archives/Public/public-lod/2011Dec/0008.html)].

https://bitbucket.org/ww/ckanrdf/overview

### Adding all descriptions to ArrayExpress experiment E-AFMX-1 "from scratch"

From URI: <http://purl.org/twc/arrayexpress/E-AFMX-1> use thedatahub local identifier `arrayexpress-e-afmx-1`, which gets a URI: <http://thedatahub.org/en/dataset/arrayexpress-e-afmx-1>

Step 1: add to a group

POST [this](https://github.com/timrdf/DataFAQs/commit/34f8703f77eccd5a68f6fccae1d4a0b5ef8e5305) to http://sparql.tw.rpi.edu/services/datafaqs/ckan/add-metadata:

```
d
```

### What's next

* [Listing twc healthdata as a LOD Cloud Bubble](https://github.com/jimmccusker/twc-healthdata/wiki/Listing-twc-healthdata-as-a-LOD-Cloud-Bubble) describes how healthdata.tw.rpi.edu uses this technique.