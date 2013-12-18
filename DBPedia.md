## dbp vs. dbo

#### 8 Dec 2013

Kingsley:

* dbp: is a legacy namespace for properties.
* dbo: is the current namespace for properties.

So, [universities in countries](http://dbpedia.org/sparql?default-graph-uri=http://dbpedia.org&query=prefix+dbpedia:+%3Chttp://dbpedia.org/resource/%3E%0D%0Aprefix+dbo:+++++%3Chttp://dbpedia.org/ontology/%3E%0D%0Aprefix+dbp:+++++%3Chttp://dbpedia.org/property/%3E%0D%0A%0D%0Aselect+%3Fcountry+count(distinct+%3Funiversity)+as+%3Fcount%0D%0Awhere+{%0D%0A+++++++++++%3Funiversity+dbo:type+dbpedia:Public_university+;%0D%0A++++++++++++dbp:country+%3Fcountry+.%0D%0A+++++++++++filter+(isIRI(%3Fcountry))%0D%0A}%0D%0Agroup+by+%3Fcountry%0D%0Aorder+by+desc(%3Fcount)&format=text/html&timeout=30000&debug=on)

## DBPedia tables

#### 12 Dec 2013

Petar Ristoski set up a [web page](http://web.informatik.uni-mannheim.de/DBpediaAsTables/DBpediaClasses.htm)  where all classes from the DBpedia ontology are available for download as separate .csv and .json files. 

#### 14 Nov 2013 

Announced the first version of [DBpedia as Tables](http://wiki.dbpedia.org/DBpediaAsTables)

## DBPedia Live

#### 12 Dec 2013

http://live.dbpedia.org announced update

## DBPedia dumps

#### older

http://dbpedia.org/downloads states the dumps we use for the latest version and 
http://downloads.dbpedia.org/ holds a dump archive

for the latest updates you can refer to live.dbpedia.org (might be unresponsive due to maintenance)

-Dimitris

