A FAqT brick contains the materials created when using [[FAqT Service]]s to analyzing a set of datasets. A FAqT brick starts as a directory structure whose contents are then loaded into a SPARQL endpoint. Each time an analysis is performed, a new *slice* is added to the brick for the current time frame, or *epoch*. The three dimensions of a FAqT brick are *dataset*, *evaluation service*, and *epoch*, as illustrated below.

<center>
<img src="https://github.com/timrdf/DataFAQs/raw/master/doc/faqt-brick/faqt-brick-dimensions.png" alt="The three dimensions of a FAqT brick are *dataset*, *evaluation service*, and *epoch*" width="400px"/>
</center>

### Directory conventions

You can choose any location for a FAqT brick directory, and you can have many FAqT bricks for different purposes. The name of a FAqT brick's root directory must be named `faqt-brick`. The core services follow directory conventions rooted on this name. For example, we can create a FAqT brick directory with the following commands:

```
mkdir ~/lebo/Desktop/faqt-brick
cd ~/lebo/Desktop/faqt-brick
datafaqs-evaluate.sh --help
```

(`DATAFAQS_HOME` must be defined as per [[Installing DataFAQs]])

```
 usage: datafaqs-evaluate.sh [-n] [--force-epoch | --reuse-epoch <existing-epoch>]
                                  [--faqts    <rdf-file> <service-uri>]
                                  [--datasets <rdf-file> <service-uri>]

            -n: perform dry run (not implemented yet).

 --force-epoch: force new epoch; ignore 'once per day' convention.

 --reuse-epoch: reapply FAqT evaluation services to datasets in existing epoch. Takes precedence over --force-epoch.

       --faqts: override the service-uri and its input (to evaluate with a different set of FAqT evaluation 

    --datasets: override the service-uri and its input (to evaluate a different set of datasets).
```


```
faqt-brick/datafaqs.localhost/epochs
```

`__PIVOT_dataset`, `__PIVOT_epoch`