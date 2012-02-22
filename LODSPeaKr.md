### What's first

* [[Getting started]]
* [[FAqT Brick Explorer]], to see how we used LODSPeaKr

### What we'll cover

This page provides some DataFAQs-specific developer notes about LODSPeaKr. Though, the best stuff is on Alvaro's [github](ttps://github.com/alangrafu/lodspeakr/wiki).

### Let's get to it

[Alvaro Graves](https://github.com/alangrafu) has a simple Linked Data publishing kit 

* http://lodspeakr.org/
* https://github.com/alangrafu/lodspeakr/wiki

This page has my DataFAQs-specific notes about lodspeakr. I'm putting the more general stuff onto his wiki directly. I've forked Alvaro's lodspeakr at https://github.com/timrdf/DataFAQs-lodspeakr to contain datafaqs-specific models and views. The plan it to always merge his latest into mine, with the only difference being my models and views.

Flush the meta/db.sqlite

```
sqlite3 meta/db.sqlite
sqlite> delete from document;
^D
```

I had to create the following diagram to keep track of the tokens that lodspeakr wants me to mention in different places. After seeing the disconnection, I proposed https://github.com/alangrafu/lodspeakr/issues/69

<img src="https://github.com/timrdf/DataFAQs/raw/master/doc/lodspeakr/lodspeakr.png" alt="lodspeakr model and view mapping"/>

### What's next

* We used LODSPeaKr to implement the [[FAqT Brick Explorer]]