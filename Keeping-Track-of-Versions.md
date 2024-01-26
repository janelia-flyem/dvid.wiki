## DVID's general revision concept

DVID might superficially seem similar to Git with its hash-based UUIDs and a DAG. But since it typically stores large volume data and allows writing data to an "open" version (what would be considered the working directory), the version UUID is generated beforehand and not based on a hash of the committed data. Some key differences to typical revision-control systems you might already be familiar with:

- All writes and deletes are done on an "open" node (similar to git's working directory) so you can overwrite data that won't be versioned. This is necessary due to the potentially massive amounts of data stored and modified. Commits will checkpoint that version so at that point, the data is secure and always available via the version UUID.

- *DVID branches require DVID commits*: A "commit" in the DVID sense *finalizes* the work on a given node and *locks* it, disallowing further edits. Locking a node is a requirement to create new, unlocked branches under it.

## Versioning workflow

Until our team reaches a conclusion on how we'd like to structure our versioning workflow, we use a simple system for tracking the "master" or production version of our data as well as which data instances correspond to key features like segmentation, grayscale, synapses, etc.

Two **keyvalue** data instances are used:
* **_branches_**: an unversioned instance with one key "master" that gives the lineage of UUIDs with the current master as the first entry.
* **_default_instances_**: a versioned instance with two keys -- "data", which stores the data instance names for "segmentation", "grayscale", "synapses", "bookmarks", and other necessary features, and "data_map", which provides the current ROI for proofreading.

The DVID console can use the above information to allow easy centering of the DAG visualization to a master node.