# Under the Hood - Some HGDB-OWL Implementation Notes

This section assumes you are somewhat familiar with the OWLAPI and explains how that API is implemented in HyperGraphDB. For many use cases you don't care about implementation details. But it can be helpful to have some idea what's happening under the hood in order to make sense of some errors or behaviors. Moreover, there are some extra APIs that you may find useful. 

## OWL Managers, Factories and HyperGraphDB Instances

In the OWLAPI, the `OWLOntologyManagerFactory` interface is the main entry point from which you create an `OWLOntologyManager` which is the a container of ontologies. You can have multiple ontology managers per process and load different versions of the "same" (i.e. having the same IRI) ontology in each one of them. In the HGDB-OWL module, there is a 1-1 correspondence between an `OWLOntologyManager` and a HyperGraphDB instance.

This strict correspondence is maintained by associating a singleton `HGDBOntologyManager` per open HyperGraphDB instance. The association is implemented in the <a target="_blank" href="http://www.hypergraphdb.org/docs/apps/owl/org/hypergraphdb/app/owl/util/ImplUtils.html"> class. You can 