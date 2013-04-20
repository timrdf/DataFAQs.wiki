[writing a pom.xml](http://maven.apache.org/pom.html)

[versioning conventions](http://www.sonatype.com/books/mvnref-book/reference/pom-relationships-sect-pom-syntax.html)

```
mvn clean install 
```

Running [mvn eclipse:eclipse](http://stackoverflow.com/questions/9989687/maven-dependencies-eclipse) will get the pom.xml dependencies into the Eclipse project (see [guide-ide-eclipse](http://maven.apache.org/guides/mini/guide-ide-eclipse.html)). It will blow away your existing .eclipse preferences. Not as cool as what [this pom.xml](https://github.com/timrdf/DataFAQs/blob/master/src/java/sadi-services/pom.xml) does, but it works.