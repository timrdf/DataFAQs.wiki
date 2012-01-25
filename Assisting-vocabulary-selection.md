How does DataFAQs play a role in vocabulary selection? Would DataFAQs be used as part of an iterative process? 

The vocabulary that one chooses to model their domain is critically important. Although many vocabularies may adequately communicate our interests, some vocabularies have more **practical** value than others.

To take an example from [our most recent conversion](http://thedatahub.org/dataset/biographical-directory-of-the-united-states-congress#), consider:

```
:congressperson_49 
  dcterms:isReferencedBy 
   <http://logd.tw.rpi.edu/source/congress-gov/dataset/biographical-directory-of-the-united-states-congress/version/2012-Jan-04> ;
   void:inDataset 
    <http://logd.tw.rpi.edu/source/congress-gov/dataset/biographical-directory-of-the-united-states-congress/version/2012-Jan-04> ;
   a local_vocab:Congressperson , foaf:Person ;
   foaf:firstName "John" ;
   foaf:family_name "BULL" ;
   e1:congress biographical-directory-of-the-united-states-congress:congress_0 ;
   foaf:memberOf biographical-directory-of-the-united-states-congress:congress_0 ;
   foaf:workInfoHomepage <http://bioguide.congress.gov/scripts/biodisplay.pl?index=B001047> , <http://bioguide.congress.gov/scripts/guidedisplay.pl?index=B001047> , <http://bioguide.congress.gov/scripts/bib
display.pl?index=B001047> ;
   con:preferredURI biographical-directory-of-the-united-states-congress:B001047 ;
   prov:specializationOf biographical-directory-of-the-united-states-congress:B001047 ;
   e1:doc "2012-01-04T02:12:01" ;
   dbpediaprop:state value_of_state:SC ;
```

DataFAQs can and will be used to assist vocabulary selection.

It is important to remember that DataFAQs is not only a resource that provides "grades" for datasets that you ask it about. More importantly, it is a **framework** that allows any stakeholder to reflect their needs, interests, or preferences when it comes to the quality of any dataset.