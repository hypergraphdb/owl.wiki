This page is just to collect notes that will be relevant to place in a more structured documentation about the module.

## Versioning

* The API will allow you to create a revision even when there aren't any changes. Since a revision is always associated with a unique change set, if the last set of changes is always associated with the current revision, internally an empty change set will be added to the graph only for the purpose of creating the revision. An end-user facing interface (GUI or CLI) would normally not let the user create such empty revisions, or make it a special operation with a "--force" flag or something.