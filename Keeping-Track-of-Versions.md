## DVID's general revision concept

DVID might superficially seem similar to Git with its hash-based UUIDs and a DAG. But since it typically stores large volume data, it does in fact have to work in a centralized fashion. Some key differences to typical revision-control systems you might already be familiar with:

- As long as no versioning APIs are called, no versioning is being done, and all writes are performed destructively.

- *Git commits are DVID branches*: To create a new revision, you create a new branch below a parent UUID. This means that versioning is *exclusively* handled by creating new branches. Threads of serial commits, typical of systems like Git or Subversion, don't exist as a separate concept, but can easily be emulated.

- *DVID branches require DVID commits*: A "commit" in the DVID sense *finalizes* the work on a given node and *locks* it, disallowing further edits. Locking a node is a requirement to create new, unlocked branches under it.

## Versioning workflow

Until our team reaches a conclusion on how we'd like to structure our versioning workflow, we use a simple system for tracking the "master" or production version of our data as well as which data instances correspond to key features like segmentation, grayscale, synapses, etc.

Two **keyvalue** data instances are used:
* **_branches_**: an unversioned instance with one key "master" that gives the lineage of UUIDs with the current master as the first entry.
* **_default_instances_**: a versioned instance with two keys -- "data", which stores the data instance names for "segmentation", "grayscale", "synapses", "bookmarks", and other necessary features, and "data_map", which provides the current ROI for proofreading.

The DVID console can use the above information to allow easy centering of the DAG visualization to a master node.