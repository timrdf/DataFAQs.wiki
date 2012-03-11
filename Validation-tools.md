This listing is ordered from most specific to more holistic validation.

### Check a URI with Vapour

http://validator.linkeddata.org/vapour

### Check syntax of an RDF file

[W3C RDF Validation Service](http://www.w3.org/RDF/Validator/) checks the syntax of the given text or the text at a given URI.

### Check a CKAN/thedatahub.org dataset for lodcloud group worthiness

LOD Cloud validator 

The [CKAN LOD Validator](http://www4.wiwiss.fu-berlin.de/lodcloud/ckan/validator/validate.php) checks that the description of your data set is complete. 

http://www4.wiwiss.fu-berlin.de/lodcloud/ckan/validator/ shows the validation results.

### Check the dataset's SPARQL endpoint with Mondeca

[Status page](http://labs.mondeca.com/sparqlEndpointsStatus/) created from their [SPARQL endpoint](http://labs.mondeca.com/sparqlEndpointsStatus/endpoint/endpoint.html)

### SPARQL query about CKAN/thedatahub.org datasets

http://semantic.ckan.net/snorql/

```
SELECT DISTINCT * WHERE {
  ?s a dcat:Dataset; dc:isPartOf <http://ckan.net/group/datafaqs> .
}
LIMIT 10
```

### Get the LODCloud source data

[query](http://semantic.ckan.net/snorql/?query=SELECT+DISTINCT+%3Fsource+%3Fsource_size+%3Ftarget+%3Ftarget_size+%3Fedge_thickness+%0D%0AWHERE+{%0D%0A++%3Fsource+%0D%0A+++++void%3Asubset+%3Flinkset%0D%0A++.%0D%0A++%3Flinkset%0D%0A+++++a+void%3ALinkset%3B%0D%0A+++++void%3Atarget+%3Fsource%3B%0D%0A+++++void%3Atarget+%3Ftarget%0D%0A++.%0D%0A++optional{%3Flinkset+void%3Atriples+%3Fedge_thickness}%0D%0A++optional{%3Fsource++void%3Atriples+%3Fsource_size}%0D%0A++optional{%3Ftarget++void%3Atriples+%3Ftarget_size}%0D%0A++filter%28%3Fsource+!%3D+%3Ftarget%29%0D%0A}%0D%0ALIMIT+10) http://semantic.ckan.net/snorql/

```
SELECT DISTINCT ?source ?source_size ?target ?target_size ?edge_thickness 
WHERE {
  ?source 
     void:subset ?linkset
  .
  ?linkset
     a void:Linkset;
     void:target ?source;
     void:target ?target
  .
  filter(?source != ?target)
  optional{?linkset void:triples ?edge_thickness}
  optional{?source  void:triples ?source_size}
  optional{?target  void:triples ?target_size}
}
LIMIT 10
```

### Others

* http://linkeddata.informatik.hu-berlin.de/uridbg/
* https://github.com/cgueret/LinkedData-QA
* https://github.com/cgueret/CKAN-network-builder
* http://ckan.org/2012/01/09/qa-on-thedatahub/
* <http://ideas.okfn.org/ideas/375/opendata-validation-service> "The project aims at providing a web app to check for "Openness" of data catalogs and individual entries..." openness" as a dimension of quality...
* http://aksw.org/projects/LODStats, http://stats.lod2.eu, http://stats.lod2.eu/rdfdoc/?errors=1, http://stats.lod2.eu/stats (see doc/email)
* SEALS http://www.seals-project.eu/
* http://www.oeg-upm.net/oops



### Other listings

* http://pedantic-web.org/tools.html
* http://www.delicious.com/jonphipps/useful_tool+rdf