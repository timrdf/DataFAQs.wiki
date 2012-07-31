### What is first

* [[FAqT Service]]
* http://code.google.com/p/sadi/wiki/InvokingServicesWithParameters

### Let's get to it!

If you POST an instance of SecondaryParameters to a SADI service, it can use them to control its behavior.

```
[] a hello:SecondaryParameters; 
   hello:author_identification_stance hello:conservative .
```

The RDF above can be queried from within a FAqT Service with the following python/SuRF code:

```
      # Query the RDF graph POSTed: input.session.default_store.execute
      query = select('?stance').where(('?parameters', a, ns.HELLO['SecondaryParameters']),
                                      ('?parameters', ns.HELLO['author_identification_stance'], '?stance'))
      results = input.session.default_store.execute(query)
      for binding in results:
         print 'parameter! ' + binding[0]
```

### What is next