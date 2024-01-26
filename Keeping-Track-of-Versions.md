## DVID's Versioning

DVID might superficially seem similar to Git with its hash-based UUIDs and a DAG. But since it typically stores large volume data and allows writing data to an "open" version (what would be considered the working directory), the version UUID is generated beforehand and not based on a hash of the committed data. Some key differences to typical revision-control systems you might already be familiar with:

- All writes and deletes are done on an "open" node (similar to git's working directory) so you can overwrite data that won't be versioned. This is necessary due to the potentially massive amounts of data stored and modified. Commits will checkpoint that version so at that point, the data is secure and always available via the version UUID.

- *DVID branches require DVID commits*: A "commit" in the DVID sense *finalizes* the work on a given node and *locks* it, disallowing further edits. Locking a node is a requirement to create new, unlocked branches under it.
