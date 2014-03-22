### What is first

### What we will cover

### Let's get to it

#### Datasets

* 2014, in progress ([crawl announcement](http://lists.w3.org/Archives/Public/semantic-web/2014Feb/0055.html), [challenge site](http://challenge.semanticweb.org/2014/))
* 2013 - (There was no 2013 crawl, confirmed by [Andreas Harth](http://harth.org/andreas/) on 22 March 2014)
* 2012, 1.4BQ / 17GB ([page](http://km.aifb.kit.edu/projects/btc-2012/)) -- be careful, file names collide!
* 2011, 2BQ / 20GB ([page](http://km.aifb.kit.edu/projects/btc-2011/))
* 2010, 3.2BQ / 27GB ([page](http://km.aifb.kit.edu/projects/btc-2010/))
* 2009, 1.4 BQ / 17GB ([page](http://km.aifb.kit.edu/projects/btc-2009/))
    * btc-2009-chunk-000.gz: 202MB => 2.4GB (x 116 chunks = 275GB)

##### 2009 BTC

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

datatyped literals look like:

```
<http://ajft.org/2004/10/07/208-0861_img.jpg> <http://www.w3.org/2000/10/swap/pim/exif#dateTime> "2004-10-07T07:36:51+1000" <http://ajft.org/rdf/ajft.rdf> .
<http://ajft.org/2004/10/15/208-0868_img.jpg> <http://www.w3.org/2000/10/swap/pim/exif#dateTime> "2004-10-15T20:57:52+1000" <http://ajft.org/2004/10/15/208-0868_img.rdf> .
<http://ajft.org/2004/10/15/208-0868_img.jpg> <http://www.w3.org/2000/10/swap/pim/exif#dateTime> "2004-10-15T20:57:52+1000" <http://ajft.org/rdf/ajft.rdf> .
```
#### Questions

* How many contexts (i.e. dereferenced URIs)?

### What is next

* [Characterizing a list of RDF node URIs](https://github.com/timrdf/vsr/wiki/Characterizing-a-list-of-RDF-node-URIs)