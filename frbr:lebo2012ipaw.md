This page provides supplemental material for our IPAW 2012 paper, "Towards Unified Provenance Granularities". If you'd like to know something that isn't here, feel free to contact [Tim Lebo](http://tw.rpi.edu/instances/TimLebo).

* [IPAW 2012 program](http://ipaw2012.bren.ucsb.edu/index.php/Program#10:45.E2.80.9312:00_-_Session_2:_Web)
* [paper](https://github.com/timrdf/DataFAQs/blob/master/doc/papers/lebo2012ipaw.pdf)
* [slides](https://github.com/timrdf/DataFAQs/blob/master/doc/presentations/2012.06.20_lebo-ipaw.ppt.pdf)
* [springer](http://link.springer.com/chapter/10.1007%2F978-3-642-34222-6_4?LI=true) and [acm](http://dl.acm.org/citation.cfm?id=2406447) listings.

### Tools mentioned in Section 3

Most of the links on this page refer to materials in https://github.com/timrdf/csv2rdf4lod-automation

* retrievals provenance: [pcurl.sh](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Script:-pcurl.sh) and [pcurl.py](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Script:-pcurl.py)
* preparations provenance: [justify.sh](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Script:-justify.sh)
* conversions provenance: csv2rdf4lod asserts provenance during conversion. It knows where the inputs and outputs will be stored on the web and describes them in RDF, VoID, PML, DCTERMs, etc.
* publishings provenance: pvload.sh uses pcurl.sh to retrieve an RDF file at a URL, loads it into the given named graph, and inserts provenance about the URL retrieval and graph load into the same named graph. files are placed into htdocs to suit the locations asserted by the converter. Discussed at [Named graphs that know where they came from](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Named-graphs-that-know-where-they-came-from).

### URLs mentioned in Section 3

The following URLs were abbreviated for space considerations:

* e.g. http://logd.tw.rpi.edu/source/mta-info/dataset/station-table/version/2010-Dec-20 (a dataset's URI)
* e.g. http://logd.tw.rpi.edu/source/mta-info/dataset/station-table/version/2010-Dec-20/station_2 (a data element URI - responds to RDF conneg) 
* e.g. http://logd.tw.rpi.edu/source/mta-info/dataset/station-table/vocab/ (namespace for the dataset's vocabulary - classes and predicates)

### Tools and Service mentioned in Section 5

* [named-graph-derivation.rpy](https://github.com/timrdf/DataFAQs/blob/master/services/sadi/faqt/provenance/named-graph-derivation.py) implements the SADI service that provides the PROV-O abstraction of the granular PML captured by csv2rdf4lod.
* [lodspeakr](https://github.com/alangrafu/lodspeakr/wiki) was used to create [views](http://aquarius.tw.rpi.edu/prov-wg-dev/provenance/http/logd.tw.rpi.edu/source/lebot/dataset/golfers/version/2012-Mar-17) of the main provenance for each stage of conversion.
* A [SADI hello world](https://github.com/timrdf/csv2rdf4lod-automation/wiki/SADI-Semantic-Web-Services-framework) as a client
* [Making a SADI service](https://github.com/timrdf/DataFAQs/wiki/SADI-Semantic-Web-Services-framework)