### What is first

### What we will cover

This page describes my first foray into the Billion Triples Challenge crawls. It's some preliminaries to compare Prizms' results to the rest of Linked Data that was created using other methods.

### Let's get to it

#### Data (i.e. '[givens](http://books.google.com/books/about/Raw_Data_Is_an_Oxymoron.html?id=oARaHF4D6h0C)')

Four crawls are available, a fifth is being done as we speak (Mar 2014).

* 2014, in progress ([crawl announcement](http://lists.w3.org/Archives/Public/semantic-web/2014Feb/0055.html), [challenge site](http://challenge.semanticweb.org/2014/))
* 2013 - (There was no 2013 crawl, confirmed by [Andreas Harth](http://harth.org/andreas/) on 22 March 2014)
* 2012, 1.4BQ / 17GB ([page](http://km.aifb.kit.edu/projects/btc-2012/))
    * be careful, **file names collide!**
    * also has squid access log
    * also has 302/303 redirects
* 2011, 2BQ / 20GB ([page](http://km.aifb.kit.edu/projects/btc-2011/))
    * also has squid access log ([format](http://wiki.squid-cache.org/Features/LogFormat))
    * also has 302/303 redirects
* 2010, 3.2BQ / 27GB ([page](http://km.aifb.kit.edu/projects/btc-2010/))
    * also has 302/303 redirects
* 2009, 1.4BQ / 17GB ([page](http://km.aifb.kit.edu/projects/btc-2009/))
    * btc-2009-chunk-000.gz: 202MB => 2.4GB (x 116 chunks = 275GB)
* 2008, 450 MQ / 160GB (uncompressed)
    * Not readily available; as reported in Andreas' thesis.
* annually to 2003, but not available.

##### N-Quads format

btc-2009-chunk-000.gz starts out as `S P O C`:
```
<Date:1988> <http://www.aktors.org/ontology/portal#year-of> "1988" <http://www.hyphen.info/rdf/csukData/edinburgh/EdinburghPublications4.rdf> .
<Date:1988> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.aktors.org/ontology/portal#Calendar-Date> <http://www.hyphen.info/rdf/csukData/edinburgh/EdinburghPublications4.rdf> .
<Date:1991> <http://www.aktors.org/ontology/portal#year-of> "1991" <http://www.hyphen.info/rdf/csukData/edinburgh/EdinburghPublications4.rdf> .
<Date:1991> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.aktors.org/ontology/portal#Calendar-Date> <http://www.hyphen.info/rdf/csukData/edinburgh/EdinburghPublications4.rdf> .
<Date:1997> <http://www.aktors.org/ontology/portal#year-of> "1997" <http://www.hyphen.info/rdf/csukData/edinburgh/EdinburghPublications4.rdf> .
<Date:1997> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.aktors.org/ontology/portal#Calendar-Date> <http://www.hyphen.info/rdf/csukData/edinburgh/EdinburghPublications4.rdf> .
<Date:2000> <http://www.aktors.org/ontology/portal#year-of> "2000" <http://www.hyphen.info/rdf/csukData/edinburgh/EdinburghPublications4.rdf> .
<Date:2000> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.aktors.org/ontology/portal#Calendar-Date> <http://www.hyphen.info/rdf/csukData/edinburgh/EdinburghPublications4.rdf> .
<Date:Apr2001> <http://www.aktors.org/ontology/portal#month-of> "4" <http://www.hyphen.info/rdf/csukData/edinburgh/EdinburghPublications7.rdf> .
<Date:Apr2001> <http://www.aktors.org/ontology/portal#year-of> "2001" <http://www.hyphen.info/rdf/csukData/edinburgh/EdinburghPublications7.rdf> .
```

datatyped literals look like `S P O^^D C`:

```
<http://140.203.154.158:8081/browse/PLUGIN-9> <http://baetle.googlecode.com/svn/ns/#due_date> "2008-06-01T23:00:00Z"^^<http://www.w3.org/2001/XMLSchema#dateTime> <http://140.203.154.158:8081/RDFDump/RDFDump.rdf> .
<http://140.203.154.158:8081/browse/PLUGIN-9> <http://baetle.googlecode.com/svn/ns/#updated> "2008-05-30T11:44:17Z"^^<http://www.w3.org/2001/XMLSchema#dateTime> <http://140.203.154.158:8081/RDFDump/RDFDump.rdf> .
<http://140.203.154.158:8081/browse/PLUGIN-9> <http://purl.org/dc/terms/created> "2008-05-30T11:44:17Z"^^<http://www.w3.org/2001/XMLSchema#dateTime> <http://140.203.154.158:8081/RDFDump/RDFDump.rdf> .
<http://140.203.154.158:8083/browse/RDFBUG-6> <http://baetle.googlecode.com/svn/ns/#created> "2008-06-16T16:01:51Z"^^<http://www.w3.org/2001/XMLSchema#dateTime> <http://140.203.154.158:8083/RDFDump/RDFDump.rdf> .
```

#### Contexts

The fourth element of N-QUADs is the *context*, which is the URI from which the `S P O` came when it was dereferenced. Here's a summary, then we describe how we got it.

* 2014, in progress
* 2013 - (There was no 2013 crawl)
* 2012, 1.4BQ / 17GB ([page](http://km.aifb.kit.edu/projects/btc-2012/)) -- be careful, file names collide!
    * Crawled 837 domains (TODO: PLDs?) (top: data.gov.uk with 751,352,061 triples)
* 2011, 2BQ / 20GB ([page](http://km.aifb.kit.edu/projects/btc-2011/))
    * Crawled 790 domains (TODO: PLDs?) (top: hi5.com with 1,367,024,669 triples)
* 2010, 3.2BQ / 27GB ([page](http://km.aifb.kit.edu/projects/btc-2010/))
    * Crawled 18,596 domains (TODO: PLDs?) (top: kaufkauf.net with 1,616,059,815 triples)
* 2009, 1.4BQ / 17GB ([page](http://km.aifb.kit.edu/projects/btc-2009/))
    * Crawled 129,500 domains (TODO: PLDs?) (top: dbpedia.org with 251,672,363 triples)

We can get the context occurrences by stripping away the SPO with `gunzip -c ../source/*.gz | awk '{print $(NF-1)}' | gzip > c.gz`:

```
$ gunzip -c manual/c.gz | head
<http://www.hyphen.info/rdf/csukData/edinburgh/EdinburghPublications4.rdf>
<http://www.hyphen.info/rdf/csukData/edinburgh/EdinburghPublications4.rdf>
<http://www.hyphen.info/rdf/csukData/edinburgh/EdinburghPublications4.rdf>
<http://www.hyphen.info/rdf/csukData/edinburgh/EdinburghPublications4.rdf>
<http://www.hyphen.info/rdf/csukData/edinburgh/EdinburghPublications4.rdf>
<http://www.hyphen.info/rdf/csukData/edinburgh/EdinburghPublications4.rdf>
<http://www.hyphen.info/rdf/csukData/edinburgh/EdinburghPublications4.rdf>
<http://www.hyphen.info/rdf/csukData/edinburgh/EdinburghPublications4.rdf>
<http://www.hyphen.info/rdf/csukData/edinburgh/EdinburghPublications7.rdf>
<http://www.hyphen.info/rdf/csukData/edinburgh/EdinburghPublications7.rdf>
```

`gunzip -c ../c.gz | sed 's/^<//;s/>$//' | head | java edu.rpi.tw.string.uri.TldManager + > counts.csv 2> /dev/null` gives unsorted:

```
$ head -3 counts.csv
deambulando.com 9
hodgepodgekitchen.blogspot.com 210
omaralarabi.blogspot.com 225
```

`cat counts.csv | sort -u | sort -k 2 -n -r > counts-sorted.csv` sorts by number of occurrences:

```
$ head counts-sorted.csv 
dbpedia.org 251672363
livejournal.com 133266746
rkbexplorer.com 94739389
geonames.org 84896760
mybloglog.com 61339034
sioc-project.org 51552171
qdos.com 23970898
hi5.com 23745914
kanzaki.com 22843734
rdfabout.com 17691303
```

#### URI Treemap

Find out how many triples come from each URL request with [vsr](https://github.com/timrdf/vsr/wiki)'s `gunzip -c ../c.gz | sed 's/^<//;s/>$//' | java edu.rpi.tw.string.chartree.CharTreeEntry - > char_tree.csv`

```
$ cat char_tree.csv | sort -k 2 -n -r
http://www.hyphen.info/rdf/30.xml 182
http://www.hyphen.info/rdf/26.xml 126
http://www.hyphen.info/rdf/20.xml 86
http://www.hyphen.info/rdf/40.xml 52
http://www.christiansurfers.net/feed.aspx 48
http://www.hyphen.info/rdf/35.xml 38
http://www.hyphen.info/rdf/18.xml 37
```

Break out into a tree with `gunzip -c ../c.gz | sed 's/^<//;s/>$//' | java edu.rpi.tw.string.chartree.CharTreeEntry + > char_tree.pretty`

```
$ cat source/contexts.csv 
ftp://darthmouth.edu/files/blah1.csv
ftp://darthmouth.edu/files/blah2.csv
mailto:ivan@w3c.org
mailto:tim@w3c.org
http://www.hyphen.info/rdf/30.xml
http://www.hyphen.info/rdf/26.xml
http://www.hyphen.info/rdf/20.xml
http://www.hyphen.info/rdf/20.xml
http://www.hyphen.info/rdf/40.xml
http://www.hyphen.info/rdf/40.xml
http://www.hyphen.info/rdf/40.xml
http://www.hyphen.info/rdf/40
http://www.hyphen.info/rdf/40
http://www.christiansurfers.net/feed.aspx
http://www.hyphen.info/rdf/35.xml
http://www.hyphen.info/rdf/18.xml

$ cat source/contexts.csv | java mil.afrl.rrs.ifsb.bte.CharTreeEntry +
ftp://darthmouth.edu/files/blah _/2
 1.csv 1
 2.csv 1
mailto: _/2
 ivan@w3c.org 1
 tim@w3c.org 1
http://www. _/12
 hyphen.info/rdf/ _/11
  3 _/2
   0.xml 1
   5.xml 1
  2 _/3
   6.xml 1
   0.xml 2
  40 2/3
   .xml 3
  18.xml 1
 christiansurfers.net/feed.aspx 1
```

#### Partition Contexts by PLD and domain

We need to divvy up the URIs by PLD and domains, so that we can run CharTree without blowing memory.

With input `http://www.hyphen.info/rdf/40.xml`, produce the following description in N-TRIPLES (extends the [Between The Edges](https://github.com/timrdf/DataFAQs/wiki/BTE-Between-The-Edges) vocab):
```
<http://www.hyphen.info/rdf/40.xml> bte:root <http://www.hyphen.info> .
<http://www.hyphen.info> bte:pld <http://hyphen.info>
<http://hyphen.info> a bte:PayLevelDomain .
```

bte:pld rdfs:subPropertyOf bte:broader .

Lean on TDB to handle the disk packing beyond memory. [tdbloader](http://jena.apache.org/documentation/tdb/commands.html#tdbloader) accepts N-TRIPLEs on stdin (e.g. `rapper -g -o ntriples manual/contexts.ttl | tdbloader --loc=b -`)

`gunzip -c ../c.gz | sed 's/^<//;s/>$//' | head | java edu.rpi.tw.string.uri.TldManager +3`

```
$ cat source/contexts.csv 
ftp://darthmouth.edu/files/blah1.csv
ftp://darthmouth.edu/files/blah2.csv
mailto:ivan@w3c.org
mailto:tim@w3c.org
http://www.hyphen.info/rdf/30.xml
http://www.hyphen.info/rdf/26.xml
http://www.hyphen.info/rdf/20.xml
http://www.hyphen.info/rdf/20.xml
http://www.hyphen.info/rdf/40.xml
http://www.hyphen.info/rdf/40.xml
http://www.hyphen.info/rdf/40.xml
http://www.hyphen.info/rdf/40
http://www.hyphen.info/rdf/40
http://www.christiansurfers.net/feed.aspx
http://www.hyphen.info/rdf/35.xml
http://www.hyphen.info/rdf/18.xml

$ cat source/contexts.csv | java edu.rpi.tw.string.uri.TldManager -=3 | head -7
<http://www.hyphen.info/rdf/30.xml> <http://purl.org/twc/vocab/between-the-edges/root> <http://www.hyphen.info> .
<http://www.hyphen.info> <http://purl.org/twc/vocab/between-the-edges/pld> <http://hyphen.info> .
<http://hyphen.info> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://purl.org/twc/vocab/between-the-edges/PayLevelDomain> .

<http://www.christiansurfers.net/feed.aspx> <http://purl.org/twc/vocab/between-the-edges/root> <http://www.christiansurfers.net> .
<http://www.christiansurfers.net> <http://purl.org/twc/vocab/between-the-edges/pld> <http://christiansurfers.net> .
<http://christiansurfers.net> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://purl.org/twc/vocab/between-the-edges/PayLevelDomain> .

$ cat source/contexts.csv | java edu.rpi.tw.string.uri.TldManager -=3 | tdbloader --loc=manual/contexts.tdb -

$ cat manual/plds.rq 
prefix bte: <http://purl.org/twc/vocab/between-the-edges/>
select distinct ?domain ?pld
where {
   ?domain bte:pld ?pld
}

$ tdbquery --loc=manual/contexts.tdb --query=manual/plds.rq 
---------------------------------------------------------------------
| domain                            | pld                           |
=====================================================================
| <http://www.hyphen.info>          | <http://hyphen.info>          |
| <http://www.christiansurfers.net> | <http://christiansurfers.net> |
---------------------------------------------------------------------

$ cat source/contexts.csv | java edu.rpi.tw.string.uri.TldManager -=3 | tdbloader --loc=manual/contexts.tdb -

$ cat manual/pld-counts.rq 
prefix bte: <http://purl.org/twc/vocab/between-the-edges/>
select ?pld (count(distinct *) as ?count)
where {
   ?url bte:root ?domain .
                 ?domain bte:pld ?pld
}
group by ?pld

$ cat source/
.svn/         contexts.csv  

$ cat source/contexts.csv | sort -u
ftp://darthmouth.edu/files/blah1.csv
ftp://darthmouth.edu/files/blah2.csv
http://www.christiansurfers.net/feed.aspx
http://www.hyphen.info/rdf/18.xml
http://www.hyphen.info/rdf/20.xml
http://www.hyphen.info/rdf/26.xml
http://www.hyphen.info/rdf/30.xml
http://www.hyphen.info/rdf/35.xml
http://www.hyphen.info/rdf/40
http://www.hyphen.info/rdf/40.xml
mailto:ivan@w3c.org
mailto:tim@w3c.org

$ tdbquery --loc=manual/contexts.tdb --query=manual/pld-counts.rq 
-----------------------------------------
| pld                           | count |
=========================================
| <http://christiansurfers.net> | 1     |
| <http://hyphen.info>          | 7     |
-----------------------------------------
```

The "three triples per context" triples from `edu.rpi.tw.string.uri.TldManager` loaded into TDB:

* 2014, in progress
* 2013 - (There was no 2013 crawl)
* 2012, 1.4BQ / 17GB ([page](http://km.aifb.kit.edu/projects/btc-2012/)) -- be careful, file names collide!
    * `Completed: 4,203,389,676 triples loaded in 35,219.66 seconds [Rate: 119,347.80 per second]` (2.3GB)
    * 108,007 domains from 829 Pay Level Domains.
* 2011, 2BQ / 20GB ([page](http://km.aifb.kit.edu/projects/btc-2011/))
    * `Completed: 6,505,105,773 triples loaded in 42,869.01 seconds [Rate: 151,743.80 per second]` (1.9GB)
    * 240,053 domains from 793 Pay Level Domains.
* 2010, 3.2BQ / 27GB ([page](http://km.aifb.kit.edu/projects/btc-2010/))
    * `Completed: 9,513,046,755 triples loaded in 54,151.56 seconds [Rate: 175,674.47 per second]` (2.1GB)
    * 443,530 domains from 18,575 Pay Level Domains.
* 2009, 1.4BQ / 17GB ([page](http://km.aifb.kit.edu/projects/btc-2009/))
    * `Completed: 3,358,556,031 triples loaded in 29,998.14 seconds [Rate: 111,958.81 per second]` (11GB)
    * ? domains from 129,400 Pay Level Domains.

#### Questions

* What does the CharTree look like for properties (`$2`), classes  (`$2=rdf:type $3`), or instances (`$1 || uri($3) && !$2=rdf:type`)?

### What is next

* [Characterizing a list of RDF node URIs](https://github.com/timrdf/vsr/wiki/Characterizing-a-list-of-RDF-node-URIs)