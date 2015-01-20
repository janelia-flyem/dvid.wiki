Planned and Existing Features for DVID:

**Distributed operation**: Once a DVID repo is created and loaded with data, it can be pushed to 
remote sites using an optional ROI as well as pulled. Each DVID server chooses how much of the data set is 
held locally. 

_Status: Repo push with optional data instance specification added in September 2014.  See [published one-column repo](http://emdata.janelia.org).  Pull ability to be added Q1 2015.  Improved testing and throughput as time permits._

**Versioning**: Each version of a DVID repo corresponds to a node in a version DAG 
(Directed Acyclic Graph). Versions are identified through a UUID that can be composed locally 
yet are unique globally. 
Versioning and distribution follow patterns similar to distributed version control systems like git and 
mercurial. Provenance is kept in the DAG.

_Status: Simple DAG and UUID support implemented.  "Sparse" Version compression was introduced in August 2014 and 
is undergoing testing/refinement.  There are plans to implement slower but more git-like versioning support via
content-addressable hashes when adding support for unordered key-value stores like Scality._

**Denormalized Views**: For any node in the version DAG, we can choose to create denormalized 
views that accelerate particular access patterns. For example, multiscale2d (quadtree) data 
can be created for XY, XZ, and YZ orthogonal views or sparse volumes can compactly describe a neuron. 
The extra denormalized data is kept in the datastore until a node is archived, which removes all 
denormalized key­-value pairs associated with that version node. Views of the same data will be eventually 
consistent.

_Status: Multi-scale 2d images in XY, XZ, YZ, surface voxels and sparse volumes implemented. 
Multi-scale 3d is planned with no set timeline.  Framework for syncing of denormalized views planned Q4 2014._

**Flexible Data Types**: DVID provides a well­-defined interface to data type code that can be 
easily added by users. A DVID server provides HTTP and RPC APIs, authentication, authorization, 
versioning, provenance, and storage engines. It delegates datatype­-specific commands and processing to 
data type code. As long as a DVID type can return data for its implemented commands, we don’t care how 
its implemented. 

_Status: Variety of voxel types, multiscale2d, label map, label graph, key-value, and ROI implemented. FUSE 
interface for key-value type working but not heavily used.  Authentication and authorization support planned 
Q4 2014, likely using Google or other provider authentication + tokens similar to github API._

**Scalable Storage Engine**: Although DVID may support polyglot persistence
(i.e., allow use of relational, graph, or NoSQL databases), we are initially focused on 
key­-value stores. DVID has an abstract key­-value interface to its swappable storage engine. 
We choose a key­-value interface because (1) there are a large number of high­-performance, open­-source 
implementations that run from embedded to clustered systems, (2) the surface area of the API is very 
small, even after adding important cases like bulk loads or sequential key read/write, and 
(3) novel technology tends to match key­-value interfaces, 
e.g., [Seagate's Kinetic Open Storage Platform](https://developers.seagate.com/display/KV/Kinetic+Open+Storage+Documentation+Wiki).
As storage becomes more log structured, the key-value API becomes a more natural fit.

_Status: Currently built with [Basho-tuned leveldb](https://github.com/basho/leveldb) and
other leveldb variants have been tested successfully in past:
[Google's open source version](https://code.google.com/p/leveldb/) and
[HyperLevelDB](https://github.com/rescrv/HyperLevelDB).  RocksDB and/or ForestDB support is planned. Added 
[Lightning MDB](http://symas.com/mdb/) and also experimental use of 
[Bolt](https://github.com/boltdb/bolt), although neither have been tuned to work as well as
the leveldb variants.  Google datastore support planned Q1 2015.  Clustered DB or object-value store support planned Q1-Q2 2015 (Scality and possibly FoundationDB drivers).
Direct support of Seagate Kinetic drives via their
[protobuf protocol](https://github.com/Seagate/kinetic-protocol) is planned in 2015, depending on availability of drives and developer time._
