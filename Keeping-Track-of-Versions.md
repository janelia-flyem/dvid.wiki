Until our team reaches a conclusion on how we'd like to structure our versioning workflow, we use a simple system for tracking the "master" or production version of our data as well as which data instances correspond to key features like segmentation, grayscale, synapses, etc.

Two **keyvalue** data instances are used:
* **_branches_**: an unversioned instance with one key "master" that gives the lineage of UUIDs with the current master as the first entry.
* **_default_instances_**: a versioned instance with two keys -- "data", which stores the data instance names for "segmentation", "grayscale", "synapses", "bookmarks", and other necessary features, and "data_map", which provides the current ROI for proofreading.

The DVID console can use the above information to allow easy centering of the DAG visualization to a master node.