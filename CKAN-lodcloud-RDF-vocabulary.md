### What's first

* [[Getting started]] - the starting point for DataFAQs.
* [[CKAN]] - walks through how to create and update dataset listings, both manually and automatically.

### What we'll cover

The [[CKAN]] infrastructure and it's flagship instance http://datahub.io can be used for any kind of dataset, and the [lodcloud group](http://thedatahub.org/group/lodcloud) is a Data Hub group that focuses on listing the bubbles in the [LOD Cloud diagram](http://richard.cyganiak.de/2007/10/lod/). So, there are additional hurdles that a Linked Data publisher must jump through to be included in the LOD Cloud Diagram (in addition to listing it on Data Hub). These requirements are a Good Thing, since it provides a concrete target for Linked Data publishers to achieve.

* URIs must dereference ([Guidelines](http://www.w3.org/wiki/TaskForces/CommunityProjects/LinkingOpenData/DataSets/CKANmetainformation)).
* Must cite (or be cited) 50 or more URIs in other datasets ([Guidelines](http://www.w3.org/wiki/TaskForces/CommunityProjects/LinkingOpenData/DataSets/CKANmetainformation)).
* Describe your dataset according to [Guidelines](http://www.w3.org/wiki/TaskForces/CommunityProjects/LinkingOpenData/DataSets/CKANmetainformation)  (we'll expand on this in this page, since it is less than straightforward).
* Tag newly added data sets with **lod** ([lodcloud group](http://thedatahub.org/group/lodcloud), [Guidelines](http://www.w3.org/wiki/TaskForces/CommunityProjects/LinkingOpenData/DataSets/CKANmetainformation)).
* [Validate](http://wifo5-03.informatik.uni-mannheim.de/lodcloud/ckan/validator/validate.php) to level three.

After you validate to level three, cygri or Anja need to add it to the lodcloud group, which is done by [public-lod email](http://lists.w3.org/Archives/Public/public-lod/2011Dec/0008.html): 

* "If you write an email to me or Anja, then we add it as soon as we get around to it."
* "If you don't write an email, then it will be added whenever we do the next update of the diagram."

This page outlines the metadata that the [lodcloud group](http://datahub.io/group/lodcloud) uses to describe each bubble of the LOD Cloud diagram, and describes some services that can help you along in the process.

### Let's get to it

The following two pages are intended to be "[equivalent](http://lists.w3.org/Archives/Public/public-lod/2011Dec/0008.html)" descriptions for how to annotate the CKAN entry for your LOD Cloud bubble:

* http://www.w3.org/wiki/TaskForces/CommunityProjects/LinkingOpenData/DataSets/CKANmetainformation (we'll primarily refer to this one)
* http://wifo5-03.informatik.uni-mannheim.de/lodcloud/ckan/validator/levels.html

Although "[Most of it can be expressed in VoID](http://lists.w3.org/Archives/Public/public-lod/2011Dec/0008.html)", it isn't clear how, since there doesn't seem to be an authoritative RDF representation for a LOD Cloud bubble. Some work that has attempted it:

* There's an RDFization that takes most of [CKANmetainformation](http://www.w3.org/wiki/TaskForces/CommunityProjects/LinkingOpenData/DataSets/CKANmetainformation) into account at http://semantic.ckan.net/ [[cygri email](http://lists.w3.org/Archives/Public/public-lod/2011Dec/0008.html)].
* http://dsi.lod-cloud.net/ shows a query of RDF describing lodcloud [[email to public-lod](http://lists.w3.org/Archives/Public/public-lod/2011Dec/0000.html)].
* https://bitbucket.org/ww/ckanrdf/overview produces RDF from a CKAN entry, but it doesn't account for the lodcloud conventions established in [CKANmetainformation](http://www.w3.org/wiki/TaskForces/CommunityProjects/LinkingOpenData/DataSets/CKANmetainformation).
* Will Waites has done quite a bit of [really nice work](https://bitbucket.org/okfn/gockan), which he describes [here](http://river.styx.org/ww/2011/04/semantic-ckan-revisited). The RDF representation that gockan provided was really great. I've cached [an example](https://github.com/timrdf/DataFAQs/blob/master/services/sadi/ckan/lift-ckan-materials/GoLD-farmers-market.ttl) back when it was running.

Since there isn't an authoritative RDFization, we created our own. Hopefully, all of these will converge at some point.

* [add-metadata.py](https://github.com/timrdf/DataFAQs/blob/master/services/sadi/ckan/add-metadata.py) is a SADI service that accepts a "proper" RDF description of a LOD Cloud bubble and updates the corresponding CKAN entry.
    * e.g., __POSTing__ [twc-healthdata.ttl](https://github.com/timrdf/DataFAQs/blob/master/services/sadi/ckan/add-metadata-materials/sample-inputs/twc-healthdata.ttl) __to__ [add-metadata.py](https://github.com/timrdf/DataFAQs/blob/master/services/sadi/ckan/add-metadata.py) __modifies__ http://datahub.io/dataset/twc-healthdata.
* [lift-ckan.py](https://github.com/timrdf/DataFAQs/blob/master/services/sadi/ckan/lift-ckan.py) is a SADI service that accepts an instance of [datafaqs](http://prefix.cc/datafaqs):CKANDataset and returns a "proper" RDF description as a LOD Cloud bubble.
    * e.g. __POSTing__ [twc-healthdata.ttl](https://github.com/timrdf/DataFAQs/blob/master/services/sadi/ckan/lift-ckan-materials/sample-inputs/twc-healthdata.ttl) __to__ [lift-ckan.py](https://github.com/timrdf/DataFAQs/blob/master/services/sadi/ckan/lift-ckan.py) __returns__ [twc-healthdata.ttl.out](https://github.com/timrdf/DataFAQs/blob/master/services/sadi/ckan/lift-ckan-materials/sample-inputs/twc-healthdata.ttl.out).


#### How to handle: Level 2 (minimal) Missing example URI

When [validator](http://wifo5-03.informatik.uni-mannheim.de/lodcloud/ckan/validator/validate.php) reports: _Missing example URI. Please provide an example URI if available in the Downloads & Resources section, using one of the following formats: example/rdf+xml, example/turtle, example/ntriples, example/x-ntriples, example/x-quads, example/rdfa, example/x-trig._

Find an interesting example resource:

```
prefix void: <http://rdfs.org/ns/void#> 

select distinct ?dataset ?eg 
where {
  ?dataset void:exampleResource ?eg
  filter(!regex(str(?eg),'thing'))
}
limit 1
```

Then, click around the CKAN web UI:

* http://datahub.io/dataset/twc-healthdata -> "[Resources (edit)](http://datahub.io/dataset/editresources/twc-healthdata)"
* "[New resource...](http://datahub.io/dataset/editresources/twc-healthdata#)" in lower left.
* "[Link to a file](http://datahub.io/dataset/editresources/twc-healthdata#link-file)"
* Paste in the `File URL` (e.g. http://purl.org/twc/health/source/hub-healthdata-gov/dataset/hospital-compare/version/2012-Jul-17/provider/010054) and click `Add`.
    * __Name__: Example URI
    * __Description__: An example URI in this dataset.
    * __Resource type__: Data file.
    * __Size (bytes)__: (enter value from: `curl > b; du -sh b`)
    * __Mimetype__: application/rdf+xml
    * __Mimetype (inner)__: application/rdf+xml

Or, assert it in RDF and POST it to [add-metadata.py](https://github.com/timrdf/DataFAQs/blob/master/services/sadi/ckan/add-metadata.py):

```
@base  <http://datahub.io/> .

<dataset/twc-healthdata>
   a datafaqs:CKANDataset;
   void:exampleResource
      <http://purl.org/twc/health/source/hub-healthdata-gov/dataset/hospital-compare/version/2012-Jul-17/provider/010054>;
.
```

#### How to handle: Level 2 (minimal) Missing download(s)

When [validator](http://wifo5-03.informatik.uni-mannheim.de/lodcloud/ckan/validator/validate.php) reports: _Missing download(s). Please provide a link to the download file(s) if available in the Downloads & Resources section, using one of the following formats: application/rdf+xml, text/turtle, application/x-ntriples, application/x-nquads, application/x-trig, text/n3._

Find the data dumps using:

```
prefix void: <http://rdfs.org/ns/void#> 

select distinct ?dump
where {
  ?dataset void:dataDump ?dump
}
```

Then, click around the CKAN web UI:

* http://datahub.io/dataset/twc-healthdata -> "[Resources (edit)](http://datahub.io/dataset/editresources/twc-healthdata)"
* "[New resource...](http://datahub.io/dataset/editresources/twc-healthdata#)" in lower left.
* "[Link to a file](http://datahub.io/dataset/editresources/twc-healthdata#link-file)"
* Paste in the `File URL` (e.g. http://purl.org/twc/health/source/hub-healthdata-gov/dataset/hospital-compare/version/2012-Jul-17/provider/010054) and click `Add`.
    * __Name__: Download File
    * __Description__: 
    * __Resource type__: 
    * __Size (bytes)__: 
    * __Mimetype__:
    * __Mimetype (inner)__:

Or, assert it in RDF and POST it to [add-metadata.py](https://github.com/timrdf/DataFAQs/blob/master/services/sadi/ckan/add-metadata.py):

```
@base  <http://datahub.io/> .

<dataset/twc-healthdata>
   a datafaqs:CKANDataset;
```


#### How to handle Level 3: Missing publisher information

When [validator](http://wifo5-03.informatik.uni-mannheim.de/lodcloud/ckan/validator/validate.php) reports: _Missing publisher information. Please provide a tag indicating if the dataset was published by the producer of the data, or by a third party. The tag should be one of: published-by-producer, published-by-third-party._

```
@base  <http://datahub.io/> .

<dataset/twc-healthdata>
   a datafaqs:CKANDataset;
   moat:taggedWithTag #<tag/published-by-producer>; 
                      <tag/published-by-third-party>; 
.
```

#### How to handle Level 3: Missing proprietary vocabulary information

When [validator](http://wifo5-03.informatik.uni-mannheim.de/lodcloud/ckan/validator/validate.php) reports: _Missing proprietary vocabulary information. Please provide a tag indicating if the dataset does not contain proprietary vocabulary terms, or if it contains proprietary terms, if they are dereferenceable or not. The tag should be one of: deref-vocab, no-deref-vocab, no-proprietary-vocab._

Then, click around the CKAN web UI:

* http://datahub.io/dataset/twc-healthdata -> "[Resources (edit)](http://datahub.io/dataset/editresources/twc-healthdata)"
* "[New resource...](http://datahub.io/dataset/editresources/twc-healthdata#)" in lower left.
* "[Link to a file](http://datahub.io/dataset/editresources/twc-healthdata#link-file)"
* Paste in the `File URL` (e.g. http://purl.org/twc/health/source/hub-healthdata-gov/dataset/hospital-compare/version/2012-Jul-17/provider/010054) and click `Add`.
    * __Name__: 
    * __Description__: 
    * __Resource type__: 
    * __Size (bytes)__: 
    * __Mimetype__:
    * __Mimetype (inner)__:

Or, assert it in RDF and POST it to [add-metadata.py](https://github.com/timrdf/DataFAQs/blob/master/services/sadi/ckan/add-metadata.py):

```
@base  <http://datahub.io/> .

<dataset/twc-healthdata>
   a datafaqs:CKANDataset;
   moat:taggedWithTag #<tag/no-proprietary-vocab>;
                       <tag/no-deref-vocab>;
                      #<tag/deref-vocab>;
.
```


#### How to handle Level 3: Missing instance namespace

When [validator](http://wifo5-03.informatik.uni-mannheim.de/lodcloud/ckan/validator/validate.php) reports: _Missing instance namespace. Please provide the namespace used for instances of the dataset. For example, the namespace for DBpedia instances is http://dbpedia.org/resource/. This will be used to detect who links to your dataset._

Then, click around the CKAN web UI:

* http://datahub.io/dataset/twc-healthdata -> "[(Edit)](http://datahub.io/dataset/edit/twc-healthdata)"
* "[Extras](http://datahub.io/dataset/edit/twc-healthdata#extras)" on left.
* Under an empty `Add...` enter
    * __Key__: `namespace`
    * __Value__: `http://purl.org/twc/health/`
* Click "Save Changes"

Or, assert it in RDF and POST it to [add-metadata.py](https://github.com/timrdf/DataFAQs/blob/master/services/sadi/ckan/add-metadata.py):

```
@base  <http://datahub.io/> .

<dataset/twc-healthdata>
   a datafaqs:CKANDataset;
   void:uriSpace "http://purl.org/twc/health/";
.
```

#### How to handle Level 3: Missing voiD or Semantic Sitemap

When [validator](http://wifo5-03.informatik.uni-mannheim.de/lodcloud/ckan/validator/validate.php) reports: _Missing voiD or Semantic Sitemap. Please provide a link to a voiD description or XML Sitemap if available in the Downloads & Resources section, using one of the following formats: meta/void, meta/sitemap._

Then, click around the CKAN web UI:

* http://datahub.io/dataset/twc-healthdata -> "[Resources (edit)](http://datahub.io/dataset/editresources/twc-healthdata)"
* "[New resource...](http://datahub.io/dataset/editresources/twc-healthdata#)" in lower left.
* "[Link to a file](http://datahub.io/dataset/editresources/twc-healthdata#link-file)"
* Paste in the `File URL` (e.g. http://healthdata.tw.rpi.edu/void) and click `Add`.
    * __Name__: VoID Listing
    * __Description__: 
    * __Format__: `meta/void` (per convention established in [Guidelines](http://www.w3.org/wiki/TaskForces/CommunityProjects/LinkingOpenData/DataSets/CKANmetainformation))
    * __Resource type__: Data File
    * __Size (bytes)__: 
    * __Mimetype__: `text/turtle`
    * __Mimetype (inner)__: `text/turtle`
* Click "Save Changes"

Or, assert it in RDF and POST it to [add-metadata.py](https://github.com/timrdf/DataFAQs/blob/master/services/sadi/ckan/add-metadata.py):

```
@base  <http://datahub.io/> .

<http://healthdata.tw.rpi.edu/void>
   a void:DatasetDescription;
   foaf:primaryTopic <dataset/twc-healthdata>;
.
```

#### How to handle Level 3: Missing information on vocabulary mappings

When [validator](http://wifo5-03.informatik.uni-mannheim.de/lodcloud/ckan/validator/validate.php) reports: _Missing information on vocabulary mappings. Indicate whether mappings for proprietary vocabulary terms are provided (owl:equivalentClass, owl:equivalentProperty, rdfs:subClassOf, and/or rdfs:subPropertyOf links, or mappings expressed as RIF rules or using the R2R Mapping Language) by using the tag vocab-mappings. Use no-vocab-mappings otherwise._

Then, click around the CKAN web UI:

* http://datahub.io/dataset/twc-healthdata -> "[Resources (edit)](http://datahub.io/dataset/editresources/twc-healthdata)"
* "[New resource...](http://datahub.io/dataset/editresources/twc-healthdata#)" in lower left.
* "[Link to a file](http://datahub.io/dataset/editresources/twc-healthdata#link-file)"
* Paste in the `File URL` (e.g. http://purl.org/twc/health/source/hub-healthdata-gov/dataset/hospital-compare/version/2012-Jul-17/provider/010054) and click `Add`.
    * __Name__: 
    * __Description__: 
    * __Resource type__: 
    * __Size (bytes)__: 
    * __Mimetype__:
    * __Mimetype (inner)__:
* Click "Save Changes"

Or, assert it in RDF and POST it to [add-metadata.py](https://github.com/timrdf/DataFAQs/blob/master/services/sadi/ckan/add-metadata.py):

```
@base  <http://datahub.io/> .

<dataset/twc-healthdata>
   a datafaqs:CKANDataset;
   moat:taggedWithTag <tag/vocab-mappings>;
.
```


#### How to handle Level 3: Missing vocabularies used

When [validator](http://wifo5-03.informatik.uni-mannheim.de/lodcloud/ckan/validator/validate.php) reports: _Missing vocabularies used. Provide vocabularies used by the data set as tags, e.g. format-skos, format-foaf._

Find the vocabs used with:

```
prefix rdfs:       <http://www.w3.org/2000/01/rdf-schema#>
prefix conversion: <http://purl.org/twc/vocab/conversion/>

select distinct ?vocab
where {
  {?dataset conversion:uses_predicate ?p . 
   ?p rdfs:isDefinedBy ?vocab
  }
  union {
   ?dataset conversion:uses_class ?c . 
   ?c rdfs:isDefinedBy ?vocab
  }
}
```

Then, click around the CKAN web UI:

* http://datahub.io/dataset/twc-healthdata -> "[Resources (edit)](http://datahub.io/dataset/editresources/twc-healthdata)"
* "[New resource...](http://datahub.io/dataset/editresources/twc-healthdata#)" in lower left.
* "[Link to a file](http://datahub.io/dataset/editresources/twc-healthdata#link-file)"
* Paste in the `File URL` (e.g. http://purl.org/twc/health/source/hub-healthdata-gov/dataset/hospital-compare/version/2012-Jul-17/provider/010054) and click `Add`.
    * __Name__: 
    * __Description__: 
    * __Resource type__: 
    * __Size (bytes)__: 
    * __Mimetype__:
    * __Mimetype (inner)__:
* Click "Save Changes"

Or, assert it in RDF and POST it to [add-metadata.py](https://github.com/timrdf/DataFAQs/blob/master/services/sadi/ckan/add-metadata.py):

```
@base  <http://datahub.io/> .

<dataset/twc-healthdata>
   a datafaqs:CKANDataset;
   void:vocabulary
                   <http://purl.org/linked-data/cube#>,
                   <http://purl.org/vocab/vann/>,
                   <http://usefulinc.com/ns/doap#>,
                   <http://www.w3.org/1999/02/22-rdf-syntax-ns#>,
                   <http://www.w3.org/2000/01/rdf-schema#>,
                   <http://www.w3.org/2000/10/swap/pim/contact#>,
                   <http://www.w3.org/2002/07/owl#>,
                   <http://www.w3.org/2006/vcard/ns#>,
                   <http://www.w3.org/ns/prov#>,
                   <http://xmlns.com/foaf/0.1/>;
.
```


#### How to handle Level 3: Missing information on provenance metadata

When [validator](http://wifo5-03.informatik.uni-mannheim.de/lodcloud/ckan/validator/validate.php) reports: _Missing information on provenance metadata. Indicates whether the data set provides provenance meta-information (creator of the data set, creation date, maybe creation method) as document meta-information or via a voiD description. For instance, using the dc:creator or dc:date properties. Use the tag provenance-metadata / no-provenance-metadata._

Then, click around the CKAN web UI:

* http://datahub.io/dataset/twc-healthdata -> "[Resources (edit)](http://datahub.io/dataset/editresources/twc-healthdata)"
* "[New resource...](http://datahub.io/dataset/editresources/twc-healthdata#)" in lower left.
* "[Link to a file](http://datahub.io/dataset/editresources/twc-healthdata#link-file)"
* Paste in the `File URL` (e.g. http://purl.org/twc/health/source/hub-healthdata-gov/dataset/hospital-compare/version/2012-Jul-17/provider/010054) and click `Add`.
    * __Name__: 
    * __Description__: 
    * __Resource type__: 
    * __Size (bytes)__: 
    * __Mimetype__:
    * __Mimetype (inner)__:
* Click "Save Changes"

Or, assert it in RDF and POST it to [add-metadata.py](https://github.com/timrdf/DataFAQs/blob/master/services/sadi/ckan/add-metadata.py):

```
@base  <http://datahub.io/> .

<dataset/twc-healthdata>
   a datafaqs:CKANDataset;
   moat:taggedWithTag <tag/provenance-metadata>;
                      #<tag/no-provenance-metadatavocab-mappings>;
.
```

#### How to handle Level 3: Missing mapping(s)

When [validator](http://wifo5-03.informatik.uni-mannheim.de/lodcloud/ckan/validator/validate.php) reports: _Missing mapping(s). If the data set provides vocabulary mappings to other vocabularies, provide a link to the mapping file in the Resources section, using the following format: mapping/<format>. Replace <format> with the mapping/rule language used, like R2R or RIF._


TODO: determine query that will give the eparam files:

```
<http://purl.org/twc/health/source/hub-healthdata-gov/dataset/food-recalls/version/2012-May-08/conversion/enhancement/1>
   a conversion:LayerDataset, void:Dataset;
   conversion:conversion_process [
      a conversion:EnhancementConversionProcess;
```


Then, click around the CKAN web UI:

* http://datahub.io/dataset/twc-healthdata -> "[Resources (edit)](http://datahub.io/dataset/editresources/twc-healthdata)"
* "[New resource...](http://datahub.io/dataset/editresources/twc-healthdata#)" in lower left.
* "[Link to a file](http://datahub.io/dataset/editresources/twc-healthdata#link-file)"
* Paste in the `File URL` (e.g. http://purl.org/twc/health/source/hub-healthdata-gov/dataset/hospital-compare/version/2012-Jul-17/provider/010054) and click `Add`.
    * __Name__: 
    * __Description__: 
    * __Resource type__: 
    * __Size (bytes)__: 
    * __Mimetype__:
    * __Mimetype (inner)__:
* Click "Save Changes"

Or, assert it in RDF and POST it to [add-metadata.py](https://github.com/timrdf/DataFAQs/blob/master/services/sadi/ckan/add-metadata.py):

```
@base  <http://datahub.io/> .

<dataset/twc-healthdata>
   a datafaqs:CKANDataset;
   TODO
.
```


#### How to handle Level N: next

When [validator](http://wifo5-03.informatik.uni-mannheim.de/lodcloud/ckan/validator/validate.php) reports: _TODO_

Then, click around the CKAN web UI:

* http://datahub.io/dataset/twc-healthdata -> "[Resources (edit)](http://datahub.io/dataset/editresources/twc-healthdata)"
* "[New resource...](http://datahub.io/dataset/editresources/twc-healthdata#)" in lower left.
* "[Link to a file](http://datahub.io/dataset/editresources/twc-healthdata#link-file)"
* Paste in the `File URL` (e.g. http://purl.org/twc/health/source/hub-healthdata-gov/dataset/hospital-compare/version/2012-Jul-17/provider/010054) and click `Add`.
    * __Name__: 
    * __Description__: 
    * __Resource type__: 
    * __Size (bytes)__: 
    * __Mimetype__:
    * __Mimetype (inner)__:
* Click "Save Changes"

Or, assert it in RDF and POST it to [add-metadata.py](https://github.com/timrdf/DataFAQs/blob/master/services/sadi/ckan/add-metadata.py):

```
@base  <http://datahub.io/> .

<dataset/twc-healthdata>
   a datafaqs:CKANDataset;
   TODO
.
```












### Old

<img src="https://github.com/timrdf/DataFAQs/raw/master/doc/ckan/lodcloud/vocab/ckan-lodcloud-rdf-vocabulary.png" alt="using and RDF vocabulary to describe ckan lodcloud dataset listings and using SADI services to produce and consume them to list on ckan using the ckan api"/>







### Describing Linked Data using Linked Data

Although this LOD Cloud metadata would be naturally described in RDF, using CKAN to list the bubbles requires that we contort the descriptions into the schema that CKAN uses to describe their datasets.

### Adding all descriptions to ArrayExpress experiment E-AFMX-1 "from scratch"

From URI: <http://purl.org/twc/arrayexpress/E-AFMX-1> use thedatahub local identifier `arrayexpress-e-afmx-1`, which gets a URI: <http://thedatahub.org/en/dataset/arrayexpress-e-afmx-1>

Step 1: add to a group

POST [this](https://github.com/timrdf/DataFAQs/commit/34f8703f77eccd5a68f6fccae1d4a0b5ef8e5305) to http://sparql.tw.rpi.edu/services/datafaqs/ckan/add-metadata:

```
d
```

### What's next

* [Listing twc healthdata as a LOD Cloud Bubble](https://github.com/jimmccusker/twc-healthdata/wiki/Listing-twc-healthdata-as-a-LOD-Cloud-Bubble) describes how healthdata.tw.rpi.edu uses this technique.