The `df-` scripts used to manage the [[FAqT Brick]] are guided by shell environment variables. This page lists the variables that can influence `df-` scripts.

### DATAFAQS_BASE_URI

This is the namespace that published results will be available. For example `http://sparql.tw.rpi.edu` in
`http://sparql.tw.rpi.edu/datafaqs/epoch/2012-01-19/faqt/1`.

This is needed when creating a slice of the [[FAqT Brick]].

### DATAFAQS_PUBLISH_THROUGHOUT_EPOCH

When creating a new epoch with [df-epoch](https://github.com/timrdf/DataFAQs/blob/master/bin/df-epoch.sh), if `DATAFAQS_PUBLISH_THROUGHOUT_EPOCH` is set to `true`, then it the RDF produced will be loaded as it is produced. Loading at each step in the epoch allows clients to monitor the development of an epoch from the web.

### DATAFAQS_PUBLISH_METADATA_GRAPH_NAME

defaults to `http://www.w3.org/ns/sparql-service-description#NamedGraph`

### DATAFAQS_LOG_DIR

### DATAFAQS_PUBLISH_TDB

### DATAFAQS_PUBLISH_ALLEGROGRAPH

This is not implemented. This will likely happen before Virtuoso.

### DATAFAQS_PUBLISH_VIRTUOSO

This is not implemented yet. Implementation will be taken from csv2rdf4lod-automation when we get some motivation to adopt Virtuoso. 

### CSV2RDF4LOD_HOME

### TDBROOT
