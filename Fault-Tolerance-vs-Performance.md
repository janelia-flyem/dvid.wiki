DVID is being developed as a tool for scientific research at Janelia.  Our workflows can be tailored to achieve good performance while avoiding issues sidestepped by DVID in order to make code simpler or more performant.  This page tries to document tradeoffs made during the development of DVID, both as items for review when we have more manpower as well as being explicit about edge cases where DVID may act unexpectedly.

### Properties of data instances

Data instances may have mutable properties such as "spatial extents" of a labelblk or "maximum label" of a labelvol.  When putting new data, it can be quite expensive to save these properties on every mutation of the underlying data instance or use transactions to guarantee the properties are transactionally committed with respect to data changes.

DVID development should try to guarantee consistency.  If a trade-off is made, these should be documented here.

* imageblk and labelblk Extents are not transactionally changed with new puts.