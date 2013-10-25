This page describes different FAqT Services


### wikipedia-2-dbpedia

DBPedia URI from Wikipedia page URL

Following [SADI in Java take 2](https://github.com/timrdf/DataFAQs/wiki/SADI-Semantic-Web-Services-framework#sadi-using-java-take-2):

Need to get from http://en.wikipedia.org/wiki/.us to http://dbpedia.org/resource/.us

Need to know what type http://en.wikipedia.org/wiki/.us is, and need to decorate it with foaf:isPrimaryTopicOf (or, similar) the DBPedia URI.

Dereferencing http://dbpedia.org/resource/.us gives:

```
<http://en.wikipedia.org/wiki/.us>
    foaf:primaryTopic <http://dbpedia.org/resource/.us> .
```

So, http://en.wikipedia.org/wiki/.us is a foaf:Document (by foaf:primaryTopic's domain), but we can get more specific by using http://www.geonames.org/ontology#WikipediaArticle.

When http://en.wikipedia.org/wiki/.us comes out of the SADI service, we want it to be decorated with a foaf:primaryTopic to its corresponding DBPedia URI (so, min 1 on foaf:primaryTopic).

```
mvn ca.wilkinsonlab.sadi:sadi-generator:generate-service -DserviceClass=edu.rpi.tw.data.naming.WikipediaPrimaryTopic -DinputClass=http://www.geonames.org/ontology#WikipediaArticle -Doutpu
tClass=http://purl.org/twc/vocab/data-carver#DocumentWithPrimaryTopic -DcontactEmail=lebot@rpi.edu -DserviceName=wikipedia-2-dbpedia
```

Deployed at http://datafaqstest.tw.rpi.edu/sadi-services/wikipedia-2-dbpedia

### search-lov-v1

http://lov.okfn.org/dataset/lov/apidoc/
http://lov.okfn.org/dataset/lov/api/v1/search?q=Latitude