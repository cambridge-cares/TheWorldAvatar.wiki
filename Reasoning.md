It is possible to enable reasoning on a Blazegraph namespace by adjusting some settings when first creating it. At the time of writing it is not known if it's possible to enable these settings for a namespace that already exists.

The settings that need to be adjusted are:

* `com.bigdata.rdf.sail.truthMaintenance=true`
* `com.bigdata.rdf.store.AbstractTripleStore.axiomsClass=com.bigdata.rdf.axioms.RdfsAxioms`
