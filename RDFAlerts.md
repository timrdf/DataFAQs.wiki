DERI's RDFAlerts lint service (http://swse.deri.org/RDFAlerts/) is listed at:

* https://www.w3.org/2001/sw/wiki/RDF_Alerts
* http://notes.3kbo.com/validators.

We're mirroring it in [Prizms Nodes](https://github.com/timrdf/prizms/wiki/Prizms-Nodes):

* http://opendap.tw.rpi.edu/RDFAlerts
* http://ieeevis.tw.rpi.edu/RDFAlerts
* http://lodcloud.tw.rpi.edu/RDFAlerts
* http://provenanceweb.org/RDFAlerts
* http://jefferson.tw.rpi.edu/RDFAlerts
* http://hub.tw.rpi.edu/RDFAlerts
* http://locv.tw.rpi.edu/RDFAlerts

### Mar 2014

https://groups.google.com/forum/#!topic/pedantic-web/BwNegOuIu5A

It is fading deployment at http://swse.deri.org/RDFAlerts/, since Aidan doesn't work at DERI anymore (Mar 2014). But, he can still refresh it.

However, a while back the Sindice team integrated parts of the 
RDF:Alerts service into their system. The service they built is still 
available at: 

http://inspector.sindice.com/ 

I expect this should be quite stable. 


Also, I have a WAR file to deploy the original RDFAlerts service. If 
someone were to volunteer a more permanent place to host it, or simply 
wanted to run it locally, the WAR is available here: 

http://aidanhogan.com/misc/RDFAlerts.war 

I believe you can just deploy and run directly in, e.g., Tomcat 5 or newer. 


Best, 
Aidan 

https://github.com/timrdf/DataFAQs/blob/master/lib/RDFAlerts.war

#### Source code

The code is gathering dust in the following SVN:

http://sw.deri.org/2008/12/alerts/code/

The usual disclaimers about code for research prototypes apply, particularly since I remember fiddling with parts to help with the Sindice integration. ;)

We've forked their code at https://github.com/timrdf/RDFAlerts.

On a side note, it would be a really great project for someone to look into building a more modern validator: e.g., for RDF 1.1, for syntaxes other than RDF/XML, taking into account OWL 2, etc.

The RDF:Alerts validator was a quick effort to capture the most common types of errors we were experiencing working with Web data (as discussed in this group), but I think carrying that idea further with more stable tools would be of great use to the community.

For example, we had plans for automated validator badges that publishers could display to bootstrap a minimal quality guarantee for data-sets ... but this idea (and others) fell by the wayside in the interest of making space for other projects.

### What is next

* http://validator.linkeddata.org/vapour validates Linked Data URIs.