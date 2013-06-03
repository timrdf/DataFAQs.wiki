[[FAqT Brick]] talks about how to specify and execute an analysis with:
* A set of evaluation services
* A set of datasets to evaluate
* Performed at different epochs over time

### What we will cover

The organization of a FAqT Brick was designed independently of [csv2rdf4lod-automation](https://github.com/timrdf/csv2rdf4lod-automation/wiki), but the organization "[SDV organization](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Conversion-process-phase:-name)" principles that csv2rdf4lod-automation fosters is compelling within practical applications, so this page explores how a FAqT Brick can live within a [data conversion root](https://github.com/timrdf/csv2rdf4lod-automation/wiki/csv2rdf4lod-automation-data-root). We'll use the https://github.com/timrdf/lodcloud project as a concrete example.

### Let's get to it

csv2rdf4lod organizes datasets by forming a hierarchy out of the following aspects:

* source
* dataset
* version

Using these aspects, we can create the URIs:

* http://datafaqs.tw.rpi.edu/source/epa-gov (a foaf:Organization)
* http://datafaqs.tw.rpi.edu/source/epa-gov/dataset/air-quality-system (an abstract dataset; union of versions)
* http://datafaqs.tw.rpi.edu/source/epa-gov/dataset/air-quality-system/version/2013-Jan-01 (a concrete dataset of triples created from one retrieval of EPA's data files)

faqt brick:
* epoch - dataset
* faqt - epoch
* faqt - dataset - epoch