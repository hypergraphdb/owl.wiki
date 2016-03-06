# Accessing the OWL Representation in HyperGraphDB

Here is how OWL is actually represented in HyperGraphDB and how you could use the HyperGraphDB query API to access OWL atoms instead of going through the OWLAPI.

## OWL Elements In HyperGraphDB

An OWL ontology is made of entities (classes, individuals, properties), axioms about them as well as more complex logical expressions that can be used within axioms. Oh, and <a target="_blank" href="https://www.w3.org/Submission/SWRL/">SWRL rules</a> of course! The HyperGraphDB implementation follows the OWLAPI interface and consists of an object model that covers all the different types of entities from the OWL standard specification. 

The implementation of all OWL constructs derive from the <a target="_blank" href="http://www.hypergraphdb.org/docs/apps/owl/org/hypergraphdb/app/owl/core/OWLObjectHGDB.html">OWLObjectHGDB</a> class. And they generally rely on the default Java->HyperGraphDB type mapping for database storage. To obtain the type handle for specific entity type you can go by the class name:

```
HGHandle owlClassType = graph.getTypeSystem().getTypeHandle(OWLClassHGDB.class);
List<OWLClass> allclasses =  hg.getAll(graph, hg.type(owlClassType));
```

You can lookup the implementation classnames of other OWLAPI entities from the <a target="_blank" href="http://www.hypergraphdb.org/docs/apps/owl/org/hypergraphdb/app/owl/model/package-summary.html">org.hypergraphdb.app.owl.model</a> package.

Whenever it makes sense, the implementation will be a `HGLink`. This is the case for complex expressions that have multiple operands and more importantly for axioms. In OWL, the most common axioms are either unary predicates, asserting that an individual belongs to a class or binary predicate, asserting that an individual has a certain property. But there are also n-argument axioms like the ones asserting the a given set of classes are equivalent, or that a set of classes is disjoint, or that a set of individuals are the same.  

The best way to figure the structure of the graph is to follow the implementation model from the `org.hypergraphdb.app.owl.model` package and its subpackages. A lot of the interfaces in the OWLAPI are pretty fat, which makes the whole API not very user-friendly, albeit comprehensive. In the HyperGraphDB implementation, graph linkage is used everywhere a construct refers to other constructs. In class and property assertion axioms, the order of the targets in a link matters, but not so in other axioms where a __set__ of operands is specified. Knowing that, you should be able to construct database graph queries for OWL. Below are some examples. 

## Some Sample Queries
