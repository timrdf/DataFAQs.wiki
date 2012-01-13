A FAqT brick contains the results from analyzing datasets with [[FAqT Service]]s. A FAqT brick starts as a directory structure, which is then loaded into a SPARQL endpoint. Each time an analysis is performed, a new *slice* is added to the brick.

### Directory conventions

root directory must be named "faqt-brick"

```
faqt-brick/datafaqs.localhost/epochs
```

`__PIVOT_dataset`, `__PIVOT_epoch`