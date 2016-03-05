# Accessing the OWL Representation in HyperGraphDB

Here is how OWL is actually represented in HyperGraphDB and how you could use the HyperGraphDB query API to access OWL atoms instead of going through the OWLAPI.

## OWL Elements In HyperGraphDB

An OWL ontology is made of entities (classes, individuals, properties), axioms about them as well as more complex logical expressions that can be used within axioms. Oh, and <a target="_blank" href="https://www.w3.org/Submission/SWRL/">SWRL rules</a> of course! The HyperGraphDB implementation follows the OWLAPI interface and consists of an object model that covers all the different types of entities from the OWL standard specification. 

**Entities** 

Entities all derive from the <a target="_blank" href="http://www.hypergraphdb.org/docs/apps/owl/org/hypergraphdb/app/owl/core/OWLObjectHGDB.html">OWLObjectHGDB</a> class. And they generally rely on the default Java->HyperGraphDB type mapping for database storage. To obtain the type handle for specific entity type you can go by the class name:

```
HGHandle owlClassType = graph.getTypeSystem().getTypeHandle(OWLClassHGDB.class);
List<OWLClass> allclasses =  hg.getAll(graph, hg.type(owlClassType));
```

You can lookup the implementation classnames of other OWLAPI entities from the <a target="_blank" href="http://www.hypergraphdb.org/docs/apps/owl/org/hypergraphdb/app/owl/model/package-summary.html">org.hypergraphdb.app.owl.model</a> package.

**Expressions**

**Axioms**

**Annotations**
## Some Sample Queries
