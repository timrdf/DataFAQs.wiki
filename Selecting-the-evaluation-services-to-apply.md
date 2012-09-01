### What is first

* [[Getting started]] lets you find the right series of documentation pages based on what you're looking to get out of DataFAQs.
* [[Selecting the datasets to analyze]], the other half of configuring an evaluation epoch.

The following Core Services can be used to select the evaluation services that will be applied during an evaluation epoch. Details on each are provided at [[DataFAQs Core Services]].

* select-datasets/by-ckan-group
* select-datasets/by-ckan-installation
* select-datasets/by-ckan-tag
* select-datasets/identity.
* select-datasets/via-sparql-query

### What we will cover

This page describes how to write an epoch configuration, which specifies evaluation services to apply and [datasets to analyze](Selecting the datasets to analyze). Here, we focus on selecting the evaluation services.

### Let's get to it!

The process to select evaluation services and datasets is encoded in an **epoch configuration**, which is an RDF description that uses the [PROV-O](http://www.w3.org/TR/prov-o/) vocabulary, among others.


### What is next

* [[Selecting the datasets to analyze]], the other half of configuring an evaluation epoch.
* [[DataFAQs Core Services]] provides details for each core services' implementation.