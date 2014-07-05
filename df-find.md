### What is first

### What we will cover

### Let's get to it

#### Overview

```
df-find.sh --help

df-find.sh in <epoch> datasets

   e.g. __PIVOT_epoch/2014-04-07/__PIVOT_dataset/datahub.io/dataset/aemet/dataset.ttl

df-find.sh in <epoch> invalid dataset descriptions

   e.g. __PIVOT_epoch/2014-04-07/__PIVOT_dataset/datahub.io/dataset/pokepedia-fr/augmentation-1

df-find.sh in <epoch> dataset evaluations

   e.g. __PIVOT_faqt/lodcloud.tw.rpi.edu/sadi-services/named-graphs/__PIVOT_dataset/datahub.io/dataset/aemet/__PIVOT_epoch/2014-04-07

df-find.sh in <epoch> dataset evaluation requests

   e.g. __PIVOT_faqt/lodcloud.tw.rpi.edu/sadi-services/named-graphs/__PIVOT_dataset/datahub.io/dataset/aemet/__PIVOT_epoch/2014-04-07/request.sh

df-find.sh in <epoch> datasets evaluated

   e.g. __PIVOT_epoch/2014-04-07/__PIVOT_dataset/datahub.io/dataset/aemet/dataset.ttl

df-find.sh in <epoch> incomplete evaluations

   e.g. __PIVOT_faqt/lodcloud.tw.rpi.edu/sadi-services/named-graphs/__PIVOT_dataset/datahub.io/dataset/eea/__PIVOT_epoch/2014-04-07


df-find.sh in <epoch> valid evaluations

   e.g. __PIVOT_faqt/lodcloud.tw.rpi.edu/sadi-services/named-graphs/__PIVOT_dataset/datahub.io/dataset/eagle-i-utep/__PIVOT_epoch/2014-04-07/evaluation.rdf


df-find.sh in <epoch> invalid evaluations [and CLEAR]

   e.g. __PIVOT_faqt/lodcloud.tw.rpi.edu/sadi-services/named-graphs/__PIVOT_dataset/datahub.io/dataset/radatana/__PIVOT_epoch/2014-04-07/evaluation
   [and CLEAR] - remove ALL files within the evaluation directory (i.e. request.sh, evaluation*).
```

at `lodcloud@lodcloud:~/prizms/lodcloud/data/source/datahub-io/lodcloud-group/version/faqt-brick`

#### datasets

```
$ df-find.sh in __PIVOT_epoch/2014-07-05 datasets
__PIVOT_epoch/2014-07-05/__PIVOT_dataset/datahub.io/dataset/rkb-explorer-roma/dataset.ttl
__PIVOT_epoch/2014-07-05/__PIVOT_dataset/datahub.io/dataset/southampton-ecs-eprints/dataset.ttl
__PIVOT_epoch/2014-07-05/__PIVOT_dataset/datahub.io/dataset/rkb-explorer-ecs/dataset.ttl
```

#### invalid dataset descriptions
#### dataset evaluations
#### dataset evaluation requests
#### datasets evaluated
#### incomplete evaluations
#### valid evaluations
#### invalid evaluations [and CLEAR]