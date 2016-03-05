# Under the Hood - Some HGDB-OWL Implementation Notes

This section assumes you are somewhat familiar with the OWLAPI and explains how that API is implemented in HyperGraphDB. For many use cases you don't care about implementation details. But it can be helpful to have some idea what's happening under the hood in order to make sense of some errors or behaviors. Moreover, there are some extra APIs that you may find useful. 

## OWL Managers and HyperGraphDB Instances

In the OWLAPI, the `OWLOntologyManagerFactory` interface is the main entry point from which you create an `OWLOntologyManager` which is a container of ontologies. You can have multiple ontology managers per process and load different versions of the "same" (i.e. having the same IRI) ontology in each one of them. In the HGDB-OWL module, there is a 1-1 correspondence between an `OWLOntologyManager` and a HyperGraphDB instance.

This strict correspondence is maintained by associating a singleton <a target="_blank" href="http://www.hypergraphdb.org/docs/apps/owl/org/hypergraphdb/app/owl/HGDBOntologyManager.html">HGDBOntologyManager</a> per open HyperGraphDB instance. The association is implemented in some static data structures. The <a target="_blank" href="http://www.hypergraphdb.org/docs/apps/owl/org/hypergraphdb/app/owl/HGOntologyManagerFactory.html">HGOntologyManagerFactory</a> implementation will take care of lazily creating a new manager for a given graph location and henceforth returning that same instance.

## Which Database Location?

When requesting an `OWLOntologyManager` from the `OWLOntologyManagerFactory`, there is no parameter in the OWLAPI to specify a graph location. So which database is the HGDB module implementation using? It uses a graph location specified by a system property. Code speaks a thousand words:

```
public static String graphLocation()
{
    String location = System.getProperty("hgdbowl.defaultdb");
    if (location == null)
        return System.getProperty("java.io.tmpdir") + File.separator + "hgdbowl.defaultdb";
    else
        return location;
}
```

The HGDB factory has extra methods that allow you to explicitly specify the location of the graph database, and you should use those in general because it will make your code clearer. 

## OWL Data Factories

In the OWLAPI, there is this big `OWLDataFactory` interface that you are supposed to use to create all OWL entities and axioms. The data factory is provided by the `OWLOntologyManagerFactory` mentioned above: it is common to all `OWLOntologyManager`s as per OWLAPI's design. This is because the intent is for `OWLDataFactory` to supply concrete implementations of OWL entities and axioms. But for the HyperGraphDB backed implementation, the factory also automatically persists newly created objects in the database so they acquire a `HGHandle` immediately. This has several practical advantages in that there's no need to maintain bookkeeping between what is already persisted in the database and what is still just in RAM: if you have an OWL entity created by the HGDB module, you know it has a `HGHandle` and it is already in the database. This is consistent with HyperGraphDB's philosophy of an embedded database that transparently extends RAM. 

One consequence of this is that the HyperGraphDB version of an `OWLDataFactory` is bound to a graph instance. Therefore what you'd get by calling the standard OWLAPI `OWLOntologyManagerFactory.getFactory()` method is really the factory attached to the default graph location (see above). If you want the factory attached to a given database, you should use the <a target="_blank" href="http://www.hypergraphdb.org/docs/apps/owl/org/hypergraphdb/app/owl/HGDBOntologyManager.html#getDataFactory--">HGDBOntologyManager.getDataFactory()</a> method instead.

## The HGDB Module, Indexing etc.

As with all HyperGraphDB modules, the HGDB-OWL module implements the <a target="_blank" href="http://hypergraphdb.org/docs/apps/management/org/hypergraphdb/app/management/HGApplication.html">HGApplication</a> interface so it can be installed and later removed from a given larger database instance. One of the advantages of HyperGraphDB is the customizeable type system and the peaceful coexistence of multiple models inside a single database. So it is with the OWL implementation - it comes with some type definitions and some indices that need to be added to a database instance before use. This is done by the <a target="_blank" href="http://www.hypergraphdb.org/docs/apps/owl/org/hypergraphdb/app/owl/HGDBApplication.html">HGDBApplication</a> class. You do not need to actually install the module yourself. It is done automatically by the `HGOntologyManagerFactory` implementation the first time you try to use a HyperGraphDB instance with OWL. But of course, you can explicitly pre-install the module yourself. And more importantly, you may want to remove it, which will delete all OWL data and indices, and this has to be done explicitly by the `HGDBApplication` class.

What the install method does (and the uninstall method un-does) is roughly the following:

* Register various OWL specific type implementation, including for the versioning portion, regardless of whether you use versioning or not.
* Register some indices to quickly find OWL subclasses by their superclasses and vice-versa, for quick IRI lookup and for lookup of OWL axioms by their hash codes, which are actually quite laboriously constructed and a give a pretty unique pointer to the actual axiom. 
* Create some basic OWL objects, such as the top level class, top level data and object properties, predefined OWL types etc.