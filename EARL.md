I've re-run the test suite against the following processors:

clj-rdfa, EasyRdf, librdfa, pyRdfa, RDF-RDFa-Parser, RDF::RDFa and Semargl. These were used, in addition to Green Turtle, to create an updated rollup EARL report [1]. Note that, due to changes made to the tests based on clarifications and updates to the HTML+RDFa 1.1 spec, some processors which were previously reporting 100% conformance are now failing some tests. If you are responsible for one of the processors, you might take a look at the failing tests. If you are responsible for a processor not included in the report, but you would like to be included, please submit EARL reports for those host languages and versions you would like to report on.

Gregg Kellogg
gregg@greggkellogg.net

[1] http://rdfa.info/earl-reports/earl.html
