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

### forking lodspeakr

If you want to use lodspeakr for a specific project, it is nice to fork the original and add your models and views. But if you want to do that for more than one project, github doesnt' let you fork lodspeakr twice. So, you'll have to use the command line tools to get around it.

1) fork on github - the easiest way (but only works if you want to fork once).

2) if you already have a fork via github's web site, you can still fork it from the command line.

check out lodspeakr, mv the files into the new github. commit citing his url.

make a URL to point to your install (e.g. http://purl.org/twc/projects/prov-lodspeakr/install -> https://raw.github.com/timrdf/prov-lodspeakr/master/utils/install)

change https://github.com/timrdf/prov-lodspeakr/blob/master/utils/install :
```
lodspeakr_repository="git://github.com/alangrafu/lodspeakr.git"
```

```
lodspeakr_repository="git@github.com:timrdf/prov-lodspeakr.git"
```

Tie into the Alvaro's original lodspeakr so you can get his latest changes.

```
bash-3.2$ pwd
/Users/lebot/afrl/phd/prov-wg/github/prov-lodspeakr
bash-3.2$ git remote add alvaro git@github.com:alangrafu/lodspeakr.git
bash-3.2$ git fetch alvaro
warning: no common commits
remote: Counting objects: 2218, done.
remote: Compressing objects: 100% (992/992), done.
remote: Total 2218 (delta 1197), reused 2069 (delta 1056)
Receiving objects: 100% (2218/2218), 668.72 KiB | 762 KiB/s, done.
Resolving deltas: 100% (1197/1197), done.
From github.com:alangrafu/lodspeakr
 * [new branch]      development -> alvaro/development
 * [new branch]      experimental -> alvaro/experimental
 * [new branch]      hotfixes   -> alvaro/hotfixes
 * [new branch]      master     -> alvaro/master
 * [new branch]      multiple_queries -> alvaro/multiple_queries
 * [new branch]      newNaming  -> alvaro/newNaming
 * [new branch]      priority_of_queries -> alvaro/priority_of_queries
 * [new branch]      test       -> alvaro/test
 * [new branch]      test_multiple_queries -> alvaro/test_multiple_queries
 * [new branch]      test_sqlite -> alvaro/test_sqlite
```

remove `models/*` and `views/*` from the .gitignore, since they matter now.

```
lebot@aquarius:/var/www/prov-wg/prov-lodspeakr$ cat .gitignore 
settings.inc.php
*~
cache/*
meta/*
meta/db.sqlite
```

make sure to do this before changing README and utils/install (or else:)

```
bash-3.2$ git merge alvaro/master
Auto-merging README
CONFLICT (add/add): Merge conflict in README
Auto-merging utils/install
CONFLICT (add/add): Merge conflict in utils/install
Automatic merge failed; fix conflicts and then commit the result.
```

### What's next

* We used LODSPeaKr to implement the [[FAqT Brick Explorer]]