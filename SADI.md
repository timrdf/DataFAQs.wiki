SADI, the Semantic Web-Services framework is __web services done right__, and we're excited to incorporate it as a fundamental design element for [DataFAQs](https://github.com/timrdf/DataFAQs/wiki). This page provides some information about how to set up your own SADI service, and thus a DataFAQs FAqT service.

For a walk through on how to talk to an existing SADI service, see the [page on csv2rdf4lod's wiki](https://github.com/timrdf/csv2rdf4lod-automation/wiki/SADI-Semantic-Web-Services-framework).

The following technologies are stacked together to create your sadi.py service:

* your sadi.py service
* sadi.py
* SURF
* rdflib
* python

### sadi.py

Jim McCusker contributed a python implementation to the [SADI code base](http://code.google.com/p/sadi/source/checkout), adding to the Java and Perl implementations.

The following command will add Jim McCusker's sadi.py into your Python installation:

```
sudo easy_install http://sadi.googlecode.com/files/sadi-0.1.2-py2.6.egg
```

If you want to build sadi.py yourself, use:

```
svn checkout http://sadi.googlecode.com/svn/trunk/python/sadi.python sadi.python
cd sadi.python
python setup.py bdist_egg
```

### SURF

SURF- http://code.google.com/p/surfrdf/



examples in http://code.google.com/p/twc-lobd/source/browse/#svn%2Ftrunk%2Ftwc-lobd%2Fservices%2Fsadi%2Fservices

bug Jim on http://code.google.com/p/sadi/issues/list with "sadi.py" problems.

To tell a sadi.py service that you are sending it getting turtle, use HTTP request header "Content-Type" values `text/turtle` (preferred) `application/x-turtle` (will work)

http://packages.python.org/SuRF/plugins/sparql_protocol.html

http://code.google.com/p/surfrdf/w/list

http://packages.python.org/SuRF/plugins/sparql_protocol.html

```
<class 'surf.plugin.manager.PluginNotFoundException'>: The <sparql_protocol> READER plugin was not found
```

### Identified Resource -> SameAs Resource 

running [services/sadi/contextual-inverse-functional/contextual-inverse-functional.rpy](https://github.com/timrdf/DataFAQs/blob/master/services/sadi/contextual-inverse-functional/contextual-inverse-functional.rpy):

```
python contextual-inverse-functional.rpy
```

Will launch the service at http://localhost:9090/ContextualInverseFunctional

### What's next?

Check out [[Sample FAqT deployment]] to get our finished SADI service on the web so others can use it.