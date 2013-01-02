### What is first

* [[Getting Started]]
* [[CKAN]] - an introduction to using CKAN.
* [ckanclient](http://pypi.python.org/pypi/ckanclient) - the python API we use to talk to CKAN instances.
* [[FAqT Service]] - how to create one.

### What we will cover

This page describes how to use the ckanclient within a FAqT Service to talk to a varying number of CKAN instances.

### Let's get to it!

The following services implement how to communicate to a CKAN instance for every resource processed:

* [by-ckan-installation.py](https://github.com/timrdf/DataFAQs/blob/master/services/sadi/core/select-datasets/by-ckan-installation.py#L106) parses the URI to get the base:

```
      print 'processing ' + input.subject
      base = input.subject.replace('/$','') 
      api  = base

      ckan = ckanclient.CkanClient(input.subject+'/api')
```

* [lift-ckan.py](https://github.com/timrdf/DataFAQs/blob/master/services/sadi/ckan/lift-ckan.py#L85) uses the default ckanclient, but will change it if the dataset is attributed to a CKAN instance:

```
      ckan = self.ckan
      if len(input.prov_wasAttributedTo) > 0:
         agent = input.prov_wasAttributedTo.first
         print 'CKAN: ' + agent.subject
         if ns.DATAFAQS['CKAN'] in agent.rdf_type:
            ckan = ckanclient.CkanClient(input.prov_wasAttributedTo.first.subject+'/api') 
```

### What is next