On this page, we describe how [CKAN](http://ckan.org) is used to catalog the datasets in the [[LOD Cloud]]. We start by showing how to list a dataset manually, then describe how some automation can assist the process. Next, we highlight some characteristics that CKAN collects using a manual process, to see if we can implement some [FAqT Services](FAqT Service) to help out.

How to list a version of https://scm.escience.rpi.edu/svn/public/logd-csv2rdf4lod/data/source/contactingthecongress/directory-for-the-112th-congress/?

### Manually publish a dataset on CKAN

__I.__ Go to http://thedatahub.org and create an account.

* You can create an account directly on CKAN, or use an Open ID, e.g. Google. 
* After logging in, the Data Hub will show your API key, which can be used to programmatically retrieve and update CKAN data.

__III.__ Review and accept the Open Database License

http://opendatacommons.org/licenses/odbl/1.0/

__IV.__ Add a dataset

<img src="https://github.com/timrdf/DataFAQs/raw/master/doc/ckan/tutorial/add-dataset.png" alt="screenshot: add dataset link"/>

__V.__ Have a name for your dataset

<img src="https://github.com/timrdf/DataFAQs/raw/master/doc/ckan/tutorial/title-dataset.png" alt="screenshot: add a title for the dataset"/>

A description of the dataset should be provided, as well as the URL for your dataset on CKAN. The URL follows http://thedatahub.org/dataset/<your-dataset-name>. Click "Add Dataset" as you done with the basic information. 

<img src="https://github.com/timrdf/DataFAQs/raw/master/doc/ckan/tutorial/submit-dataset-title.png" alt="screenshot: submit button to add dataset"/>

<img src="https://github.com/timrdf/DataFAQs/raw/master/doc/ckan/tutorial/dataset-added.png" alt="screenshot: dataset created confirmation"/>

*(Note, the offer to "Upload or link some data now" only appears once, but it links to the "Edit : Resources" section of the dataset page, so you can get there yourself.)*

__VI.__ Provide some additional information 

Then the page will be directed to add additional information. Additional information such as author, maintainer, contact info of the two as well as the link of the dataset should be provided. It is also preferred that data format (.ttl,.nt. or .rdf), namespaces (http://www.myData.org/), ontology (Dublin Core, FOAF), links to open dataset (number of links to DBpedia, freebase) and basic statistical information (total num of triples) are also given by the author to give a thorough view of your dataset. 

<img src="https://github.com/timrdf/DataFAQs/raw/master/doc/ckan/tutorial/add-dataset-resources.png" alt="screenshot: add a resource to the dataset by linking to a file, API, or uploading the file itself"/>

__V.__ Get the core dataset appeared online

There are 3 options to provide your data to the public. 

* Link to URL
* Link to API
* Upload a file

The first option requests a link to your data that is already available on the web. The second option is to provide the link of your service (http://dbpedia.org/sparql). Finally, you may upload your data to CKAN so that they can take care of it.

When providing a *Link to URL*, the following metadata is requested:

<img src="https://github.com/timrdf/DataFAQs/raw/master/doc/ckan/tutorial/resource-metadata.png" alt="screenshot: link to a URL metadata requested"/>

The same metadata is requested when submitting a *Link to API*; though, most fields do not suit.

### Automatically publish dataset on CKAN

There are full bunch of APIs available to access CKAN datahub with your program and they are all on RESTful request basically. The link to the description of the APIs are here http://wiki.ckan.org/API . The API clients available are PHP, Javascript, Python, Perl and command-line. 

Here is the javascript version tutorials on reading and writing data on CKAN. 

http://wiki.ckan.org/Using_the_API_with_Javascript

And the Python API :

http://pypi.python.org/pypi/ckanclient

### Characteristics of dataset on CKAN

* Metadata

Author, contact Info, description of the content of the data provide data consumer a basic idea of what the dataset is about. 

* Basic Data Quality Preview

Number of links to the open dataset, ontology give the data consumer a basic confidence in using the data. 

### Beyond data hub - and onto LOD

The Data Hub can be used for any kind of dataset, and the [LOD Cloud](http://thedatahub.org/group/lodcloud) is just one group that focuses on the LOD cloud. So, there are additional hurdles that a Linked Data publisher must jump through in addition to listing it on Data Hub.

* URIs must dereference ([Guide](http://www.w3.org/wiki/TaskForces/CommunityProjects/LinkingOpenData/DataSets/CKANmetainformation))
* Must cite (or be cited) 50 or more URIs in other datasets ([Guide](http://www.w3.org/wiki/TaskForces/CommunityProjects/LinkingOpenData/DataSets/CKANmetainformation)).
* Describe your dataset according to [Guidelines for Collecting Metadata on Linked Datasets in CKAN](http://www.w3.org/wiki/TaskForces/CommunityProjects/LinkingOpenData/DataSets/CKANmetainformation).
* Tag newly added data sets with **lod** ([lodcloud group](http://thedatahub.org/group/lodcloud), [Guide](http://www.w3.org/wiki/TaskForces/CommunityProjects/LinkingOpenData/DataSets/CKANmetainformation)).

After you validate to level three, cygri or Anja need to add it to the lodcloud group, which is done by [[public-lod email]([http://lists.w3.org/Archives/Public/public-lod/2011Dec/0008.html)]: 

* If you write an email to me or Anja, then we add it as soon as we get around to it.
* If you don't write an email, then it will be added whenever we do the next update of the diagram.

### Getting back what you put in

http://wiki.ckan.org/API

http://wiki.ckan.org/Using_the_API

Dataset's web page has the "package id" in its URL:
http://thedatahub.org/dataset/farmers-markets-geographic-data-united-states

Change the base to get to the API:
http://thedatahub.org/api/rest/package/farmers-markets-geographic-data-united-states

Group's web page has its id in its URL:
http://thedatahub.org/group/datafaqs

Change the base to get to the API:
http://thedatahub.org/api/rest/group/datafaqs

returns

```
{
   "display_name":"DataFAQs",
   "description":"",
   "title":"DataFAQs",
   "created":"2011-11-29T20:49:42.445597",
   "state":"active",
   "extras":{

   },
   "revision_id":"d9d3eca9-1a06-4d14-b269-5db44951a427",
   "packages":[
      "congresspeople",
      "farmers-markets-geographic-data-united-states",
      "white-house-visitor-access-records"
   ],
   "id":"3c5f8753-6f42-45ca-a2be-9dd53eb679b8",
   "name":"datafaqs"
}
```

List all datasets in a group?

### An overview hypermap

The following figure illustrates the major resources that can be used to figure out how to publish a Linked Data set to the lodcloud group. Clicking on the image will lead to a higher resolution PDF version with links.


<a href="https://github.com/timrdf/DataFAQs/raw/master/doc/ckan/lodcloud/lodcloud-hypermap.pdf"><img src="https://github.com/timrdf/DataFAQs/raw/master/doc/ckan/lodcloud/lodcloud-hypermap.png" alt="hypermap showing the web sites that support the lodcloud datahub group"/></a>