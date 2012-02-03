What do you want to do?

### I want to see results!

Head to http://aquarius.tw.rpi.edu/datafaqs to see the [332 lodcloud datasets](http://thedatahub.org/group/lodcloud) (those in the [LOD Cloud diagram](http://richard.cyganiak.de/2007/10/lod/)).

(We're in the process of transitioning to http://aquarius.tw.rpi.edu/projects/datafaqs.)

### I want to know why you're making DataFAQs

What is quality? 

We don't know -- and want to find out. Although we have some ideas about [what makes up data quality](Data Quality), we're really sure that others have better and different ideas. That's why DataFAQs is designed so that others can share their views on what makes "good data".

We're kicking around some ideas for using DataFAQs, and jotting notes here:

* [[Assisting vocabulary selection]]
* [[Vocabulary annotations]]
* [[Use Case: MDSA]]
* [[Use Case: Contextual Ontology Evaluation]]

### I want to evaluate others' datasets with others' existing services

This is the simplest route, since you don't have to worry about publishing data or writing an evaluation service. After you finish this, you'll probably want to move on to analyze your own datasets or write an evaluation service to reflect an aspect that you think is important for others to know about.

### I want to evaluate my own datasets with others' existing services

If you're publishing data, would you like to know what people think about it? Would you like to get status updates for how well your published data is doing? Would you like concrete, actionable analysis that leads you to publishing your better data?

We do too.

### I want to write an evaluation service 

Are you trying to use other peoples' data? Are they making it harder than it needs to be for you to use it? Want to let them know? After you go through the hassle of telling them, would you like it if other data publishers heeded your feedback without you having to lift finger?

We do too.

* [[SADI Semantic Web Services framework]]




* [[FAqT Service]] and [vocabulary](https://github.com/timrdf/DataFAQs/wiki/FAqT-Vocabulary)
* [[Sample FAqT deployment]]
* [[FAqT Brick]] of accumulated results


About FAqT evaluation services:

* [[SADI Semantic Web Services framework]] - an existing web services framework (that finally got it right!).
* [[FAqT Service]] - SADI service that evaluates datasets.
* [[FAqT Vocabulary]] - that FAqTs can/should use to be helpful in a DataFAQs environment.
* [[Sample FAqT deployment]] - they sit on the web and wait for datasets to evaluate.
* [[FAqT Brick]] - accumulation of FAqT evaluations of datasets over time.
* [[DataFAQs Core Services]] - SADI services that provide configurations for a [[FAqT Brick]].

About datasets:

* [[CKAN]] - An existing dataset cataloging architecture.
* [[CKAN lodcloud RDF vocabulary]] - an RDFS encoding of the implicit relations encoded by the lodcloud group.
* [[Missing CKAN API Key]] - is needed to make changes to CKAN via their API.
* DCAT Data Catalog Vocabulary - another convention from which one can find out about datasets.
* LOD Cloud - the subset of Linked Data that is in the lodcloud CKAN group.

Analyzing what we have:

* [[LODSPeaKr]] - Linked Data publishing kit that we're using to analyze the [[FAqT Brick]].
* [[Evaluating evaluators]]

Some implementation details:

* [[Installing DataFAQs]]
* [[DATAFAQS environment variables]]
* [[Errors]]
* [[Prototype deployment details]]

### I want some background

* Integration tools
* [[LOD Cloud]] on [[CKAN]]
* Validation tools

Related work:

* Pedantic Web Group
* Integration tools
* Validation tools
* Testing apparatuses
* frbr:lebo2012datafaqs