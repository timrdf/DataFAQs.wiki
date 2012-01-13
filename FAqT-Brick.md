A FAqT brick contains the materials created when using [[FAqT Services]] to analyzing a set of datasets. A FAqT brick starts as a directory structure, which is then loaded into a SPARQL endpoint. Each time an analysis is performed, a new *slice* is added to the brick.

### Directory conventions

root directory must be named "faqt-brick"

```
faqt-brick/datafaqs.localhost/epochs
```

`__PIVOT_dataset`, `__PIVOT_epoch`