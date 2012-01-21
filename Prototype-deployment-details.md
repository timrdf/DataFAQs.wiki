### sparql.tw

Get the DataFAQs utilities:

* `cd /opt`
* `sudo git clone git://github.com/timrdf/DataFAQs.git`

Get some dependencies:

csv2rdf4lod-automation

* `cd /opt`
* `sudo git clone git://github.com/timrdf/csv2rdf4lod-automation.git`
* `./install.sh`

tdb

* `sudo mkdir /opt/tdb`
* `cd /opt/tdb`
* `wget http://sourceforge.net/projects/jena/files/TDB/TDB-0.8.10/tdb-0.8.10.zip/download`
* `gunzip`

fuseki

* `sudo mkdir /opt/fuseki`
* `cd /opt/fuseki`
* `wget http://openjena.org/repo/org/openjena/fuseki/0.2.0/fuseki-0.2.0.zip`
* `gunzip`

rapper

* see "rapper" [here](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Installing-csv2rdf4lod-automation---complete)

Set up a [[FAqT Brick]]:

* `sudo mkdir /srv/DataFAQs;`
* `sudo chown user:group /srv/DataFAQs`
* `mkdir -p /srv/DataFAQs/default/faqt-brick`

Add the following [environment variables](DATAFAQS environment variables) in `/srv/DataFAQs/default/faqt-brick/datafaqs-source-me.sh`:

```
export DATAFAQS_HOME="/opt/DataFAQs"
export DATAFAQS_BASE_URI="http://sparql.tw.rpi.edu"
export DATAFAQS_PUBLISH_TDB="true"
export DATAFAQS_PUBLISH_TDB_DIR="" # Will be set by df-epoch.sh
export DATAFAQS_PUBLISH_THROUGHOUT_EPOCH="true"
export DATAFAQS_PUBLISH_METADATA_GRAPH_NAME="http://www.w3.org/ns/sparql-service-description#NamedGraph"
export CSV2RDF4LOD_HOME="/opt/csv2rdf4lod-automation"
export TDB_HOME="/opt/tdb/TDB-0.8.10/"
```

Link the [[FAqT Brick]] to the web:

* `sudo ln -s /srv/DataFAQs/default/faqt-brick /var/www/datafaqs/dump`
* Browse around http://sparql.tw.rpi.edu/datafaqs/dump/__PIVOT_epoch

Turn on SPARQL endpoint:


Deploy lodspeakr:

* http://aquarius.tw.rpi.edu/datafaqs-view/special/index shows classes in default graph (we aren't using the default graph)