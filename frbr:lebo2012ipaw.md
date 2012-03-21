This page provides supplemental material for our [IPAW 2012](http://ipaw2012.bren.ucsb.edu/index.php/Call_for_Participation) paper, "Resolving Incongruent Granularity in Open Provenance Environments". If you'd like to know something that isn't here, feel free to contact http://tw.rpi.edu/instances/TimLebo

Many of the links on this page refer to materials in https://github.com/timrdf/csv2rdf4lod-automation

### Tools mentioned in Section 3

* retrievals: [pcurl.sh](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Script:-pcurl.sh) and [pcurl.py](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Script:-pcurl.py)
* preparations: [justify.sh](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Script:-justify.sh)
* conversions: csv2rdf4lod asserts provenance during conversion. It knows where the inputs and outputs will be stored on the web and describes them.
* publishings: pvload.sh uses pcurl.sh to retrieve an RDF file at a URL, loads it into the given named graph, and inserts provenance about the URL retrieval and graph load into the same named graph. files are placed into htdocs to suit the locations asserted by the converter. Discussed at [Named graphs that know where they came from](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Named-graphs-that-know-where-they-came-from).