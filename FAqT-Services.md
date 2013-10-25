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
mvn ca.wilkinsonlab.sadi:sadi-generator:generate-service -DserviceClass=edu.rpi.tw.data.naming.WikipediaPrimaryTopic -DinputClass=http://www.geonames.org/ontology#WikipediaArticle -DoutputClass=http://purl.org/twc/vocab/data-carver#DocumentWithPrimaryTopic -DcontactEmail=lebot@rpi.edu -DserviceName=wikipedia-2-dbpedia
```

Deployed at http://datafaqstest.tw.rpi.edu/sadi-services/wikipedia-2-dbpedia

### search-lov-v1

Linked Open Vocabularies offers an API that is documented at http://lov.okfn.org/dataset/lov/apidoc/. For example,
http://lov.okfn.org/dataset/lov/api/v1/search?q=Movie returns 

```
{
   "count":31,
   "offset":0,
   "limit":15,
   "search_query":"Movie",
   "search_type":null,
   "search_vocSpace":null,
   "search_voc":null,
   ...
   "params":{
      "maxScore_nbMainLabel":1,
      "maxScore_nbSecLabel":1,
      "maxLovNbOcc":23,
      "maxLovNbVoc":2,
      "maxLodNbOcc":101061,
      "weightScoreNbMainLabel":0.5,
      "weightScoreNbSecLabel":0.0,
      "weightRatioSearchWordsInLabels":1.0,
      "weightLovNbOcc":0.0,
      "weightLovNbVoc":0.0,
      "weightLodNbOcc":0.7
   },
   "results":[
      {
         "uri":"http://schema.org/Movie",
         "uriPrefixed":"schema:Movie",
         "vocabulary":"http://schema.org/",
         "vocabularyLOVLink":"http://lov.okfn.org/dataset/lov/details/vocabulary_schema.html",
         "vocabularyPrefix":"schema",
         "types":[
            {
               "uri":"http://www.w3.org/2000/01/rdf-schema#Class",
               "uriPrefixed":"rdfs:Class"
            },
            {
               "uri":"http://www.w3.org/2002/07/owl#Thing",
               "uriPrefixed":"owl:Thing"
            }
         ],
         "vocSpaces":[
            {
               "uri":"http://lov.okfn.org/dataset/lov/lov#SCHEMA",
               "label":"Schema",
               "lovLink":"http://lov.okfn.org/dataset/lov/details/vocabularySpace_Schema.html"
            },
            {
               "uri":"http://lov.okfn.org/dataset/lov/lov#WEB",
               "label":"Data & Systems",
               "lovLink":"http://lov.okfn.org/dataset/lov/details/vocabularySpace_Data+%26+Systems.html"
            },
            {
               "uri":"http://lov.okfn.org/dataset/lov/lov#LOV",
               "label":"All",
               "lovLink":"http://lov.okfn.org/dataset/lov/details/vocabularySpace_All.html"
            }
         ],
         "matches":[
            {
               "property":"http://www.w3.org/2000/01/rdf-schema#label",
               "propertyPrefixed":"rdfs:label",
               "value":"Movie",
               "valueShort":"<b>Movie</b>"
            },
            {
               "property":"http://www.w3.org/2000/01/rdf-schema#comment",
               "propertyPrefixed":"rdfs:comment",
               "value":"A movie.",
               "valueShort":"A <b>movie</b>."
            }
         ],
         "score":0.6818182,
         "score_nbMainLabel":1,
         "score_nbSecLabel":1,
         "bestRatioSearchWordsInLabels":1.0,
         "lovNbOcc":1,
         "lovNbVoc":1,
         "lodNbOcc":0,
         "uricontainsSearchWords":true
      },


      {
         "uri":"http://www.ontotext.com/proton/protonext#Movie",
         "uriPrefixed":"pext:Movie",
         "vocabulary":"http://www.ontotext.com/proton/protonext",
         "vocabularyLOVLink":"http://lov.okfn.org/dataset/lov/details/vocabulary_pext.html",
         "vocabularyPrefix":"pext",
         "types":[
            {
               "uri":"http://www.w3.org/2002/07/owl#Class",
               "uriPrefixed":"owl:Class"
            },
            {
               "uri":"http://www.w3.org/2000/01/rdf-schema#Class",
               "uriPrefixed":"rdfs:Class"
            },
            {
               "uri":"http://www.w3.org/2002/07/owl#Thing",
               "uriPrefixed":"owl:Thing"
            }
         ],
         "vocSpaces":[
            {
               "uri":"http://lov.okfn.org/dataset/lov/lov#PROTON",
               "label":"PROTON",
               "lovLink":"http://lov.okfn.org/dataset/lov/details/vocabularySpace_PROTON.html"
            },
            {
               "uri":"http://lov.okfn.org/dataset/lov/lov#UPMETA",
               "label":"Upper & Meta",
               "lovLink":"http://lov.okfn.org/dataset/lov/details/vocabularySpace_Upper+%26+Meta.html"
            },
            {
               "uri":"http://lov.okfn.org/dataset/lov/lov#LOV",
               "label":"All",
               "lovLink":"http://lov.okfn.org/dataset/lov/details/vocabularySpace_All.html"
            }
         ],
         "matches":[
            {
               "property":"http://www.w3.org/2000/01/rdf-schema#label",
               "propertyPrefixed":"rdfs:label",
               "value":"Movie <span style='color:#093;'>@en</span>",
               "valueShort":"<b>Movie</b> <span style='color:#093;'>@en</span>"
            },
            {
               "property":"http://www.w3.org/2000/01/rdf-schema#comment",
               "propertyPrefixed":"rdfs:comment",
               "value":"A film, also called a movie or motion picture, is a series of still or moving images. Wikipedia. <span style='color:#093;'>@en</span>",
               "valueShort":"...film, also called a <b>movie</b> or motion picture, ... <span style='color:#093;'>@en</span>"
            }
         ],
         "score":0.6818182,
         "score_nbMainLabel":1,
         "score_nbSecLabel":1,
         "bestRatioSearchWordsInLabels":1.0,
         "lovNbOcc":0,
         "lovNbVoc":0,
         "lodNbOcc":0,
         "uricontainsSearchWords":true
      },
     ...
   ]
}
```

First, make the stub:

```
mvn ca.wilkinsonlab.sadi:sadi-generator:generate-service -DserviceClass=edu.rpi.tw.data.lov.SearchLOVv1 -DinputClass=http://www.w3.org/ns/prov#Entity -DoutputClass=http://www.w3.org/ns/prov#Entity -DcontactEmail=lebot@rpi.edu -DserviceName=search-lov-v1 -DserviceDescription="Returns a list of Classes and Properties that match a flat string search"```

Change http://www.w3.org/ns/prov#Entity to http://provenanceweb.org/ns/pml#Query and http://www.w3.org/ns/prov#Answer, respectively in the .java.