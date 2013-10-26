### What is first

GSON is a very nice Java library to map JSON into Java objects (and vice versa). Thanks to OKFN's Ross Jones for https://github.com/okfn/CKANClient-J ([my fork](https://github.com/timrdf/CKANClient-J)) and it's eloquent use of GSON. My notes about this are at [#sadi-using-java-take-2](https://github.com/timrdf/DataFAQs/wiki/SADI-Semantic-Web-Services-framework#sadi-using-java-take-2).

### Let's get to it

[List<DatasetRevision> getDatasetRevisions(String datasetName)](https://github.com/timrdf/CKANClient-J/blob/master/src/org/ckan/Client.java#L198) uses GSON.
* First, get a JSON string (with GET or POST).
* Next, create an inner class for the response.