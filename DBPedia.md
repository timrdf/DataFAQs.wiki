## dbp vs. dbo
 
* About how infoboxes are parsed (dbp vs. dbo): http://wiki.dbpedia.org/Datasets?v=bli#h338-10
* Example for how to specify an infobox mapping: http://mappings.dbpedia.org/index.php/Main_Page#Mapping_Example
* Mapping Guide: http://mappings.dbpedia.org/index.php/Mapping_Guide
* Yet another overview: http://wiki.dbpedia.org/Ontology39?v=g9b

#### 23 Jan 2014

you can improve / increate the data that are extracted from Wikipedia by better mapping the infobox to the DBpedia ontology [1] [2]
This is a crowdsourced process that needs regular updates due to changes in Wikipedia templates

Once you improve the mappings, DBpedia Live [3] will reflect all the changes (within a short time) but dbpedia.org will be updated on the next static release.

Best,
Dimitris

[1] http://mappings.dbpedia.org/index.php/Mapping_en:Infobox_German_location
[2] http://mappings.dbpedia.org/server/templatestatistics/en/?template=Infobox_German_location
[3] http://live.dbpedia.org

#### 8 Dec 2013

* dbp: is a legacy namespace for properties. (i.e. "raw infobox data")
* dbo: is the current namespace for properties.

So, [universities in countries](http://bit.ly/1iNlwE1)

```
prefix dbpedia: <http://dbpedia.org/resource/>
prefix dbo:     <http://dbpedia.org/ontology/>
prefix dbp:     <http://dbpedia.org/property/>

select ?country count(distinct ?university) as ?count
where {
           ?university dbo:type dbpedia:Public_university ;
            dbp:country ?country .
           filter (isIRI(?country))
}
group by ?country
order by desc(?count)
```

#### 7 Dec 2013

If you restrict
yourself to the DBpedia ontology, you'll get much more sensible
results.  E.g., if you execute this query on the DBpedia SPARQL
endpoint (http://dbpedia.org/sparql) (which includes the prefix
dbpedia-owl: <http://dbpedia.org/ontology/>):

```
 select ?country (count(?university) as ?count)
 where {
   ?university a dbpedia-owl:University
   optional{ ?university dbpedia-owl:country ?country}
 }
 group by ?country
```

you get much better results.  For more about the differences, see this
StackOverflow question (http://stackoverflow.com/q/17237144/1281433),
and some of the DBpedia documentation that the answer links to.

Two other cases where the noise in the raw infobox data affected people's results:

http://stackoverflow.com/q/16977418/1281433
http://stackoverflow.com/q/18834426/1281433

-Josh Taylor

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

