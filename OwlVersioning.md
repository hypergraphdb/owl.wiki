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

If you look at the <a href="http://hypergraphdb.org/docs/apps/1.4/owl/org/hypergraphdb/app/owl/versioning/Versioned.html" target="_blank">Versioned</a> interface, you will notice that it essentially exposes operations to examine the current state of the entity (working changes, current revision...) as well as modify the state by creating a new revision or revisiting an older revision.

Commonly in systems like Git or Mercurial or SVN, this is a "project" containing multiple files in filesystem directories. For OWL, this could be a single ontology or even a project consisting of several interdependent (i.e. importing each other) ontologies.

### Changes

The `Change` interface has relatively rich semantics. It defines how a change is to be applied to or rolled back from a given versioned object. It provides methods to tell whether in fact something will get changed (e.g. introducing an already known fact into a knowledge base has no effect on the state of the knowledge base) and if a change can be safely applied multiple times. Moreover, there are methods that govern how a change relates to other changes. Given two changes, do they conflict with each other? Or can we combine two changes into a single one thus simplifying a sequence of consecutive changes. One can easily imagine how the framework makes use of all those methods. The interface has been designed so that changes can be enacted and then possibly undone and also so that when merging occurs, the result can be simplified by removing redundant changes and detecting conflicts. 

A list of changes forms a <a href="http://hypergraphdb.org/docs/apps/1.4/owl/org/hypergraphdb/app/owl/versioning/ChangeSet.html" target="_blank">ChangeSet</a>. Note that even though we call it a set it's actually a list. That's because the order of changes matters. However, the term _changeset_ has been historically used in the industry. So changesets are conceptually lists of consecutive changes and they are naturally implemented as HyperGraphDB links. Given a versioned entity in some initial state, one can apply a `ChangeSet` to create a new `Revision`, which essentially represents a version of the versioned entity. While in general a changeset is a mutable object once it has been officially associated with a newly created revision, it is supposed to remain read-only and the versioning framework will never change it. Of course, given "low-level" access to the HyperGraphDB one can always hack around that invariant.

### Revisions

The term revision is used in version management because a revision also represents the act of creating a version. So the word "revision" has this double meaning of sorts in this context, both the action that leads to a new state and the new state itself. But in essence, a revision simply represents a specific version of a `Versioned` entity, a specific state at the artifact's changing history. 

One creates a revision by committing a working list of changes or by merging two or more independent revisions together. A revision by itself as an object simply captures important metadata about who is creating it, when, a comment, associated branch in the revision (more on that below) and, last but not least, the actual `Versioned` entity it belongs to. But isn't the committed `ChangeSet` also part of the revision object? No, because in the case of merging there may be multiple changesets involved!

### The Revision Graph

Revisions are connected to each other in a parent-child relationship. They form a DAG (directed acyclic graph). When a revision is created by committing changes on top of an existing revision they are connected by a HyperGraphDB (hyper)link <a href="http://hypergraphdb.org/docs/apps/1.4/owl/org/hypergraphdb/app/owl/versioning/ChangeLink.html" target="_blank">ChangeLink</a> which is a triple of the form [parent, changeset, child]. That is, a parent and a child revision are connected via a changeset. One can make multiple commits on top of a single starting revision, thus branching out in different version histories. That creates a tree-like structure. When multiple revisions are merged into a single resulting revision, the latter will have multiple parents, hence we end up with a graph like structure. But the graph of course will never have cycles. 

The revision graph is not represented by a special purpose class, it is simply the structure defined in HyperGraphDB by `Revision`s as nodes and `ChangeLink`s as hyperedges. One can perform traversals and various other graph operations directly through the HyperGraphDB API. There are some general purpose utility static methods in the <a href="http://hypergraphdb.org/docs/apps/1.4/owl/org/hypergraphdb/app/owl/versioning/versioning.html" target="_blank">versioning</a> class as well as in the <a href="http://hypergraphdb.org/docs/apps/1.4/owl/org/hypergraphdb/app/owl/versioning/VersionManager.html" target="_blank">VersionManager</a> class. More on the `VersionManager` elsewhere (link).

### Labeling

Associating user-friendly names with revision in various systems is done differently and often confusingly. The HyperGraphDB versioning framework allows for a many-to-many association between arbitrary labels and revisions. That is, you can use the same label on multiple revisions and you can also put several labels on the same revision. You can unlabel a revision and you can lookup revisions by their. It is as simple as that: general purpose tagging mechanism. No uniqueness is enforced by the framework itself. Labels are represented in HyperGraphDB by linking a label atom (a string) with a revision atom via a <a href="http://hypergraphdb.org/docs/apps/1.4/owl/org/hypergraphdb/app/owl/versioning/LabelLink.html" target="_blank">LabelLink</a>.

Note also that labels do not automatically apply to a revision's descendants. Nor do they apply to a revision lineage. They are not automatically "moved" to a newly created head revision like Mercurial does with tags or git with branches. 

### Branching

The subject of branching in distributed version control is a bit of a touchy with lots of heated debates about the "right way" to do it, especially between Mercurial and Git fans. Our notion of branching is rather aligned with <a href="https://www.mercurial-scm.org/wiki/NamedBranches" target="_blank">Mercurial's named branches</a>. We believe that is the better approach rather than branches being pointers, with local and remote pointers that need to be "tracking" each other like Git does. We fix the one annoying problem Mercurial has with its branching model: branches with multiple heads. We insist that a branch can only have a single head at any given location. When two users work in parallel on the same branch (same lineage) and when they want to synchronize their changes, they are forced to perform a merge. This enforcement is done at the layer implementing the conventional push/pull workflows.

A branch is represented as a single atom in HyperGraphDB with some attributes. Take a look at the <a href="http://hypergraphdb.org/docs/apps/1.4/owl/org/hypergraphdb/app/owl/versioning/Branch.html" target="_blank">Branch</a> class. Then each `Revision` atom that belongs to that branch explicitly links to it (recall that a `Revision` is a link that links to the versioned entity and optionally the branch it belongs to).

Both branches and labels are belong to what constitutes versioning metadata. 

### Versioning Metadata

Versioning metadata is data associated with the revision graph that is managed externally to it. What makes it special is that change history needs to be preserved just like for the regular versioned object, but it is hidden from the user and there is no notion of revisions. The history is needed because each change is a transaction that potentially has to be propagated to other peers (users at remote computers). When a user sets the working copy of a versioned to a certain revision, this should not modify the metadata view at all. That is, branches and labels should remain the same regardless of where in the main revision graph one decides to work. And in that respect, branches and labels behave similarly: they do have history and conflicts, such as when two user create the a branch with the same name, need to be addressed, but they do not affect the main revision graph and history management there does not follow the same rules.

## So how does this all apply to OWL?

In the OWL standard, the software artefact is the _ontology_ which is a collection of logical axioms, annotations, import declarations and prefix declarations. For the purposes of versioning, an ontology as uniquely identified by its _OntologyID_ is the versioned entity and modifications amount to adding and removing axioms, annotations or declarations. 