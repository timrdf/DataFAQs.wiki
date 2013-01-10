### What is first

### What we will cover


### Let's get to it!

The DataOne project is working with some documents/datasets with indexing terms, e.g.:

```
"status"|"doi:10.5063/AA/nceas.226.3"
"status"|"doi:10.5063/AA/nceas.227.15"

""snow"|"doi:10.6073/AA/knb-lter-arc.1423.1"

"%285"|"doi:10.6073/AA/knb-lter-fce.111.5"
"%285"|"doi:10.6073/AA/knb-lter-fce.112.5"
"%285"|"doi:10.6073/AA/knb-lter-fce.108.5"
```

With some quick csv2rdf4lod'ing, we can get good linked data URIs that reuse [bibo](http://prefix.cc/bibo):

```
<http://dx.doi.org/10.5063/AA/nceas.227.15>
   dcterms:isReferencedBy <http://localhost/source/patrice/dataset/index-term-doi-pairs/version/2013-Jan-09> ;
   void:inDataset <http://localhost/source/patrice/dataset/index-term-doi-pairs/version/2013-Jan-09> ;
   a index-term-doi-pairs_vocab:DigitalObject ;
   bibo:doi "10.5063/AA/nceas.227.15" ;
   ov:csvRow "2"^^xsd:integer .

<http://dx.doi.org/10.6073/AA/knb-lter-arc.1423.1>
   dcterms:isReferencedBy <http://localhost/source/patrice/dataset/index-term-doi-pairs/version/2013-Jan-09> ;
   void:inDataset <http://localhost/source/patrice/dataset/index-term-doi-pairs/version/2013-Jan-09> ;
   a index-term-doi-pairs_vocab:DigitalObject ;
   bibo:doi "10.6073/AA/knb-lter-arc.1423.1" ;
   ov:csvRow "4"^^xsd:integer .
```