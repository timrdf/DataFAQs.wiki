This page describes different FAqT Services


### DBPedia URI from Wikipedia page URL

Need to get from http://en.wikipedia.org/wiki/.us to http://dbpedia.org/resource/.us

Need to know what type http://en.wikipedia.org/wiki/.us is, and need to decorate it with foaf:isPrimaryTopicOf (or, similar) the DBPedia URI.

Dereferencing http://dbpedia.org/resource/.us gives:

```
<http://en.wikipedia.org/wiki/.us>
    foaf:primaryTopic <http://dbpedia.org/resource/.us> .
```



mvn ca.wilkinsonlab.sadi:sadi-generator:generate-service -DserviceClass=edu.rpi.tw.data.quality.sadi.faqt.lodcloud.minimal.TaggedWithTopic -DinputClass=http://purl.org/twc/vocab/datafaqs#CKANDataset -DoutputClass=http://purl.org/twc/vocab/datafaqs#Evaluated -DcontactEmail=lebot@rpi.edu -DserviceName=tagged-with-topic