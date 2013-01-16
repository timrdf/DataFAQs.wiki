### What is first

### What we will cover


### Let's get to it!

Send http://datahub.io/dataset/dbpedia to http://aquarius.tw.rpi.edu/projects/datafaqs/services/sadi/ckan/lift-ckan to get a good RDF description (dereferencing the URI doesn't provide such good RDF):

```
$ cat dbpedia.ttl 
@prefix dcat:     <http://www.w3.org/ns/dcat#> .
@prefix datafaqs: <http://purl.org/twc/vocab/datafaqs#> .

<http://datahub.io/dataset/dbpedia> a dcat:Dataset, datafaqs:CKANDataset;

$ curl -H "Content-Type: text/turtle" -d @dbpedia.ttl http://aquarius.tw.rpi.edu/projects/datafaqs/services/sadi/ckan/lift-ckan
```

http://aquarius.tw.rpi.edu/projects/datafaqs/services/sadi/faqt/vocabulary/uses/prov


### What is next