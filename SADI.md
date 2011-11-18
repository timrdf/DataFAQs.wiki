Notes also at https://github.com/timrdf/csv2rdf4lod-automation/wiki/SADI-Semantic-Web-Services-framework

SURF- http://code.google.com/p/surfrdf/

sudo easy_install http://sadi.googlecode.com/files/sadi-0.1.2-py2.6.egg

svn checkout http://sadi.googlecode.com/svn/trunk/python/sadi.python sadi.python

examples in http://code.google.com/p/twc-lobd/source/browse/#svn%2Ftrunk%2Ftwc-lobd%2Fservices%2Fsadi%2Fservices

bug Jim on http://code.google.com/p/sadi/issues/list with "sadi.py" problems.

To tell a sadi.py service that you are sending it getting turtle, use HTTP request header "Content-Type" values `text/turtle` (preferred) `application/x-turtle` (will work)

http://packages.python.org/SuRF/plugins/sparql_protocol.html

http://code.google.com/p/surfrdf/w/list

http://packages.python.org/SuRF/plugins/sparql_protocol.html

### Identified Resource -> SameAs Resource 

running [services/sadi/contextual-inverse-functional/contextual-inverse-functional.rpy](https://github.com/timrdf/DataFAQs/blob/master/services/sadi/contextual-inverse-functional/contextual-inverse-functional.rpy):

```
python contextual-inverse-functional.rpy
```

Will launch the service at http://localhost:9090/ContextualInverseFunctional
