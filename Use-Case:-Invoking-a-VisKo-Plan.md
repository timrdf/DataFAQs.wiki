### What is first

* [[Service Composition with DataFAQs]] - the generic functionality that this use case employes.

VisKo accepts queries, creates a visualization plan, and invokes it by composing web services.

### What we will cover

I want to mock this example up in full detail so that we can trace the RDF fragments through the pipeline.
From the DataFAQs perspective, http://www.adobetutorialz.com/content_images/AdobeTechnologies/PostScript/manylines.ps is a dcat:Dataset that we're trying to evaluate with services <https://raw.github.com/nicholasdelrio/visko/master/rdf/pdf-to-png.owl#pdf-to-png-as-sadi>  and <https://raw.github.com/nicholasdelrio/visko/master/rdf/ps2pdf.owl#ps2pdfService-as-sadi>, but I need to add the functionality to grab the output of the former and feed into the input of the latter. Once that's done, we'll have invoked a visko query plan, captured provenance of the invocation (including the original plan), and offered up the results in VoID, SD, and PROV linked data glory.

How to use DataFAQs to implement the VisKo query submission and invocation. This will lead to some new features of DataFAQs.

### Let's get to it!

Notes at http://titanpad.com/ZeiMd7cOHj

[visko-planner.py](https://github.com/timrdf/DataFAQs/blob/master/services/sadi/core/select-faqts/visko-planner.py) is a FAqT Selector Service that accepts "VisKo queries" and returns a service composition plan to achieve the requested visualization.

* Deployed at http://aquarius.tw.rpi.edu/projects/datafaqs/services/sadi/core/select-faqts/visko-planner
* The input to the planner [manylines.ttl](https://github.com/timrdf/DataFAQs/blob/master/services/sadi/core/select-faqts/visko-planner-materials/sample-inputs/manylines.ttl) asks for a postscript file to be viewed in Firefox.
* Here is an RDF/XML version of the above planner input [manylinesQueryPlanRequest.owl](https://raw.github.com/nicholasdelrio/visko-rdf/master/rdf/queries/manylinesQueryPlanRequest.owl#manylinesQueryPlanRequest)
* The class definition for a [QueryPlanRequest](https://raw.github.com/nicholasdelrio/visko-rdf/master/rdf/ontology/visko-query.owl#QueryPlanRequest)
* Planner is invoked with `curl -H "Content-Type: text/turtle" -d @manylines.ttl http://aquarius.tw.rpi.edu/projects/datafaqs/services/sadi/core/select-faqts/visko-planner`
* Nick's planner is located [here](http://iw.cs.utep.edu/visko-sadi/planner), and takes [manylinesQueryPlanRequest.owl](https://raw.github.com/nicholasdelrio/visko-rdf/master/rdf/queries/manylinesQueryPlanRequest.owl#manylinesQueryPlanRequest) as input. (Returns 0 pipelines because TDB KB is outdated. I'll fix this very soon)

TODO: We want it to return something like:

```
<service-invocation-2>   # Do this one second.
  a prov:Activity;
  prov:wasAttributedTo <https://raw.github.com/nicholasdelrio/visko/master/rdf/ps2pdf.owl#ps2pdfService-as-sadi>;
  prov:wasInformedBy <service-invocation-1>;
.

<service-invocation-1>   # Do this one first
   a prov:Activity;
     prov:wasAttributedTo <https://raw.github.com/nicholasdelrio/visko/master/rdf/pdf-to-png.owl#pdf-to-png-as-sadi>; 
     prov:used <http://www.adobetutorialz.com/content_images/AdobeTechnologies/PostScript/manylines.ps>;
.

<https://raw.github.com/nicholasdelrio/visko/master/rdf/pdf-to-png.owl#pdf-to-png-as-sadi>        
  a datafaqs:SADIService, OWLS:Service, prov:Agent;
  .
<https://raw.github.com/nicholasdelrio/visko/master/rdf/ps2pdf.owl#ps2pdfService-as-sadi>
  a datafaqs:SADIService, OWLS:Service, prov:Agent;
.

# TODO: plus anything that DataFAQs core needs!
```

http://iw.cs.utep.edu/visko-web/ViskoServletManager?requestType=query-triple-store&query= sits behind http://iw.cs.utep.edu/visko-web/sparql-query.html


Nick has the ps2pdf and pdf2png services hosted here: http://iw.cs.utep.edu:8080/toolkits-sadi/


### What is next

* [[Service Composition with DataFAQs]] - the generic functionality that this use case employes.