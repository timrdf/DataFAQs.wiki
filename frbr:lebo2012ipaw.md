This page provide supplemental material for my IPAW 2012 paper.

### Tools mentioned in Section 3

* retrievals: pcurl.sh and pcurl.py
* preparations: justify.sh
* conversions: csv2rdf4lod asserts provenance during conversion. It knows where the inputs and outputs will be stored on the web and describes them.
* publishings: pvload.sh uses pcurl.sh to retrieve an RDF file at a URL, loads it into the given named graph, and inserts provenance about the URL retrieval and graph load into the same named graph. files are placed into htdocs to suit the locations asserted by the converter.