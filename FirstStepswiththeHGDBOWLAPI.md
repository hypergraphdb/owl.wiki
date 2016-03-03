# First Steps with the HGDB OWL API

## Obtaining an Ontology Manager

The `OWLOntologyManager` is the main entry point to the OWL API. You can have multiple managers, but each is linked to a single database location. To obtain an `OWLOntologyManager` use the `org.hypergraphdb.app.owl.HGOntologyManagerFactory`:

```
import org.hypergraphdb.app.owl.HGOntologyManagerFactory;

OWLOntologyManager manager = new HGOntologyManagerFactory().buildOntologyManager();
```

The OWLAPI design is a bit confusion on the scope of ontology managers or OWL data factories and the relationship between them. In the HyperGraphDB implementation, there is a singleton `OWLOngologyManager` maintained for each database instance. The default database location for the manager returned in the above call will be whatever is specified in `System.getProperty("hgdbowl.defaultdb")`. If no such property is present, it will go in your OS temp folder. You can specify the database location as a method argument instead:

```
HGDBOntologyManager manager = HGOntologyManagerFactory.getOntologyManager("/var/db/owldata");
```

The `HGDBOntologyManager` interface inherits from `OWLOntologyManager`, extending it with HGDB implementation specific facilities such as obtaining a `VersionManager`, or the underlying database repository instance etc.

Once you have an `OWLOntologyManager`, you can essentially forget about HyperGraphDB and simply use the OWLAPI interface. Every time you create an ontology and then modify it, everything is automatically persisted. Every single ontology change operation, and every single ontology query operation will be automatically wrapped into a HyperGraphDB transaction. 

## Import and Exporting Ontologies to/from a HyperGraphDB Instance

If you have an OWL ontology document in one of the standard serialization formats at an accessible URL or a file, you can import it through the `HGDBOntologyManager` interface mentioned:

```
String dblocation = "/var/db/owldb";
HGDBOntologyManager manager = HGOntologyManagerFactory.getOntologyManager(dblocation);
HGDBOntology importedOntology = manager.importOntology(IRI.create(new File("/home/my/bla.owl")));
```

Depending on how big the ontology is, the import process may take a long time. Exporting is just as simple. Given an ontology loaded by the manager, you can export it using the already available OWLAPI `OWLOntologyManager.saveOntology` method:

```
manager.saveOntology(importedOntology, 
                     new OWLFunctionalSyntaxOntologyFormat(), 
		     IRI.create(new File("/home/me/bla.owl")));

```