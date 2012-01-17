[services/sadi/core](https://github.com/timrdf/DataFAQs/tree/master/services/sadi/core) contains the DataFAQs Core Services. DataFAQs Core Services are invoked to determine which components should be included in the **dataset** and **faqt** dimensions of a [[FAqT Brick]]'s epoch slice.

DataFAQs Core Services are [SADI](SADI Semantic Web Services framework) services, so to understand what they do we need to understand the RDF instance data that they accept and return. This page outlines each DataFAQs Core Service, links to any deployed instances of the service, cites the input and output classes, and provides sample input and output instance data.

The following namespaces are used throughout this page:

```
@prefix datafaqs: <http://purl.org/twc/vocab/datafaqs#> .
```

## select-datasets (1)

### select-datasets/by-ckan-group (1/1)

[services/sadi/core/select-datasets/by-ckan-group](https://github.com/timrdf/DataFAQs/blob/master/services/sadi/core/select-datasets/by-ckan-group.rpy) is deployed at http://sparql.tw.rpi.edu/services/datafaqs/core/select-datasets/by-ckan-group

* **input class**: datafaqs:CKANGroup
* **output class**: datafaqs:Composite

Sample input 1 ([thedatahub-datafaqs.ttl](https://github.com/timrdf/DataFAQs/blob/master/services/sadi/core/select-datasets/by-ckan-group-materials/sample-inputs/thedatahub-datafaqs.ttl)):

```
<http://ckan.net/group/datafaqs> a <http://purl.org/twc/vocab/datafaqs#CKANGroup> .
```

Sample input 2 ([thedatahub-lodcloud.ttl](https://github.com/timrdf/DataFAQs/blob/master/services/sadi/core/select-datasets/by-ckan-group-materials/sample-inputs/thedatahub-lodcloud.ttl)):

```
<http://ckan.net/group/lodcloud> a <http://purl.org/twc/vocab/datafaqs#CKANGroup> .
```

## augment-datasets (1)

### augment-datasets/with-preferred-uri-and-ckan-meta-void (1/1)

[services/sadi/core/augment-datasets/with-preferred-uri-and-ckan-meta-void](https://github.com/timrdf/DataFAQs/blob/master/services/sadi/core/augment-datasets/with-preferred-uri-and-ckan-meta-void.rpy) is deployed at http://sparql.tw.rpi.edu/services/datafaqs/core/augment-datasets/with-preferred-uri-and-ckan-meta-void

* **input class**: datafaqs:CKANDataset
* **output class**: datafaqs:WithReferences

Sample input 1 ([datafaqs-3.ttl](https://github.com/timrdf/DataFAQs/blob/master/services/sadi/core/augment-datasets/with-preferred-uri-and-ckan-meta-void-materials/sample-inputs/datafaqs-3.ttl)):

```
@prefix dcterms: <http://purl.org/dc/terms/> .

<http://ckan.net/group/datafaqs> a <http://purl.org/twc/vocab/datafaqs#Composite>;
    dcterms:hasPart 
        <http://thedatahub.org/dataset/congresspeople>,
        <http://thedatahub.org/dataset/farmers-markets-geographic-data-united-states>,
        <http://thedatahub.org/dataset/white-house-visitor-access-records> .

<http://thedatahub.org/dataset/congresspeople>                                
   a <http://purl.org/twc/vocab/datafaqs#CKANDataset> .
<http://thedatahub.org/dataset/farmers-markets-geographic-data-united-states> 
   a <http://purl.org/twc/vocab/datafaqs#CKANDataset> .
<http://thedatahub.org/dataset/white-house-visitor-access-records>            
   a <http://purl.org/twc/vocab/datafaqs#CKANDataset> .
```

## select-faqts

### select-faqts/identity

[services/sadi/core/select-faqts/identity.rpy](https://github.com/timrdf/DataFAQs/blob/master/services/sadi/core/select-faqts/identity.rpy) is deployed at http://sparql.tw.rpi.edu/services/datafaqs/core/select-faqts/identity
