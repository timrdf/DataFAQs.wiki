A FAqT brick contains the materials created when using [[FAqT Service]]s to analyzing a set of datasets. A FAqT brick starts as a directory structure whose contents are then loaded into a SPARQL endpoint. Each time an analysis is performed, a new *slice* is added to the brick for the current time frame, or *epoch*. The three dimensions of a FAqT brick are *dataset*, *evaluation service*, and *epoch* are illustrated below.

<center>
<img src="https://github.com/timrdf/DataFAQs/raw/master/doc/faqt-brick/faqt-brick-dimensions.png" alt="The three dimensions of a FAqT brick are *dataset*, *evaluation service*, and *epoch*" width="400px"/>
</center>

### Directory conventions

root directory must be named "faqt-brick"

```
faqt-brick/datafaqs.localhost/epochs
```

`__PIVOT_dataset`, `__PIVOT_epoch`