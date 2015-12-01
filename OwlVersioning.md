# The OWL Versioning API

## Introduction

Here you will find documentation on the distributed versioning implementation of OWL ontologies. This should familiar to any programmer with experience with a DVCS (http://en.wikipedia.org/wiki/Distributed_revision_control).

We do have one generalization of how things are usually done in the DVCS word in that we want to support what one might call _composite versioning_ where one create an aggregate of several versioned objects and tracks versions of the aggregate as a separate entity. More on that below.

It must be noted that the functionality described herein is intended to be abstracted into a general versioning module for any type of data. Therefore, we intentionally separate general purpose versioning concepts and APIs from OWL specifics.

## Concepts

A _versioned_ is an abstract entity that undergoes changes and therefore goes through multiple forms of itself throughout its lifetime. _Changes_ are performed in discrete steps and logically grouped as _revisions_. A revision explicitly and exactly represents a version (i.e. a particular state in time) of a versioned entity. So we have those 3 pillars for a versioning systems: the versioned entity, its revisions and the changes that lead from one revision to the next. You can peek at the API for them here:

* <a href="http://hypergraphdb.org/docs/apps/1.4/owl/org/hypergraphdb/app/owl/versioning/Versioned.html" target="_blank">Versioned</a>
* <a href="http://hypergraphdb.org/docs/apps/1.4/owl/org/hypergraphdb/app/owl/versioning/Revision.html" target="_blank">Revision</a>
* <a href="http://hypergraphdb.org/docs/apps/1.4/owl/org/hypergraphdb/app/owl/versioning/Change.html" target="_blank">Change</a>

Let's look in more detail at each one of those separately. And then we will see how they are connected together to form the complete revision graph.

### Versioned Entites

A `Versioned` entity is a software artifact that undergoes changes through a series of revisions, with the history of what changes were made recorded and the ability for multiple people to simultaneously make changes, merge their work together, rollback to a previous state, maintain multiple branches in parallel etc.

If you look at the <a href="http://hypergraphdb.org/docs/apps/1.4/owl/org/hypergraphdb/app/owl/versioning/Versioned.html" target="_blank">Versioned</a> interface, you will notice that it is essentially exposes operations to examine the current state of the entity (working changes, current revision) as well as modify the state by creating a new revision or revisiting an older revision.

Commonly in systems like Git or Mercurial or SVN, this is a "project" containing multiple files in filesystem directories. For OWL, this could be a single ontology or even a project consisting of several interdependent (i.e. importing each other) ontologies.

### Changes

The `Change` interface has relatively rich semantics. It defines how a change is to be applied to or rolled back from a given versioned object. It provides methods to tell whether in fact something will get changed (e.g. introducing an already known fact into a knowledge base has no effect on the state of the knowledge base) and if a change can be safely applied multiple times. Moreover, there are methods that govern how a change relates to other changes. Given two changes, do they conflict with each other? Or can we combine two changes into a single one thus simplifying a sequence of consecutive changes. One can easily imagine how the framework makes use of all those methods. The interface has been designed so that changes can be enacted and then possibly undone and also so that when merging occurs, the result can be simplified by removing redundant changes and detecting conflicts. 

A list of changes forms a <a href="http://hypergraphdb.org/docs/apps/1.4/owl/org/hypergraphdb/app/owl/versioning/ChangeSet.html" target="_blank">ChangeSet</a>. Note that even though we call it a set it's actually a list. That's because the order of changes matters. However, the term _changeset_ has been historically used in the industry. So changesets are conceptually lists of consecutive changes and they are naturally implemented as HyperGraphDB links. Given a versioned entity in some initial state, one can apply a `ChangeSet` to create a new `Revision`, which essentially represents a version of the versioned entity. While in general a changeset is a mutable object once it has been officially associated with a newly created revision, it is supposed to remain read-only and the versioning framework will never change it. Of course, given "low-level" access to the HyperGraphDB one can always hack around that invariant.

### Revisions

The term revision is used in version management because a revision also represents the act of creating a version. So the word "revision" has this double meaning of sorts in this context, both the action that leads to a new state and the new state itself.  

### The Revision Graph

Revisions are connected to each in a parent-child relationship. They form a DAG (directed acyclic graph).

Change sets also form a DAG, but because of composition they don't necessarily result in a revision. For example, when a creating a new revision of a project comprised of several modules, each module will have a change set committed, but it will be the project that will acquire a new revision, not the modules. Modules can be versioned independently.

### Labeling

### Branching

### Merging

## So how does this all apply to OWL?

In the OWL standard, the software artefact is the _ontology_ which is a collection of logical axioms, annotations, import declarations and prefix declarations. For the purposes of versioning, an ontology as uniquely identified by its _OntologyID_ is the versioned entity and modifications amount to adding and removing axioms, annotations or declarations. 
