Planned and Existing Features for DVID:

**Distributed operation**: Once a DVID repo is created and loaded with data, it can be pushed to 
remote sites using an optional ROI as well as pulled. Each DVID server chooses how much of the data set is 
held locally. 

_Status:_ Repo push with optional data instance specification added in September 2014 and refactored in April 2016.  See [published one-column repo](http://emdata.janelia.org).  Can push all repo data or just data corresponding to one version ("flattened" push), select particular data instances to push, and delimit the transmitted data by datatype-specific filters, e.g., "roi" for datatypes that understand voxel space (uint8blk, labelblk, labelvol, imagetile) and "tile" (xy/xz/yz) for imagetile.  Performance of push/clone operations is not impressive as of Oct 2016 and we believe creation of the [DVID Store](https://github.com/janelia-flyem/dvid/wiki/DVID-Store) will greatly improve all distribution operations.

**Versioning**: Each version of a DVID repo corresponds to a node in a version DAG 
(Directed Acyclic Graph). Versions are identified through a UUID that can be composed locally 
yet are unique globally. 
Versioning and distribution follow patterns similar to distributed version control systems like git and 
mercurial. Provenance is kept in the DAG.

_Status:_ Versioning is currently used for FlyEM production tasks.  Conflict-free merging (versions are disjoint at key-value pair level) has been implemented but not thoroughly tested or even used as a routine part of the Janelia production workflow.  There is some question whether sophisticated merging tools should be an intrinsic part of DVID or an external client of DVID that can read data from nodes and generate merged data into a child node.

**Denormalized Views**: For any node in the version DAG, we can choose to create denormalized 
views that accelerate particular access patterns. For example, imagetile (quadtree) data 
can be created for XY, XZ, and YZ orthogonal views or sparse volumes can compactly describe a neuron. 
The extra denormalized data is kept in the datastore until a node is archived, which removes all 
denormalized key­-value pairs associated with that version node. Views of the same data will be eventually 
consistent.

_Status:_ Multi-scale 2d images in XY, XZ, YZ, and sparse volumes implemented. 
Multi-scale 3d is being introduced Oct 2016 via synced instances for each level of resolution.  Rapid label surfaces was implemented but deprecated until a production client plans to use it.  Pub/sub framework for syncing is currently used for a number of datatypes that need to be coordinated (labelblk, labelvol, labelsz, annotations).  We are also looking at other methods of guaranteeing synced data using either [provably eventually consistent denormalization](http://www.confluent.io/blog/2015/03/04/turning-the-database-inside-out-with-apache-samza/) or [distributed transactions as in CockroachDB](https://github.com/cockroachdb/cockroach/blob/master/docs/design.md#message-queues).

**Flexible Data Types**: DVID provides a well­-defined interface to data type code that can be 
easily added by users. A DVID server provides HTTP and RPC APIs, versioning, provenance, storage engines, and (in the future) authentication and authorization. It delegates datatype­-specific commands and processing to 
data type code. As long as a DVID type can return data for its implemented commands, we don’t care how 
its implemented. 

_Status:_ Variety of voxel types, tiles, labels, label graph, label-aware annotations, key-value, and ROI have been implemented. As an example of a simple proxy datatype, googlevoxels proxies requests between DVID and the Google BrainMaps API, taking care of OAuth2 authentication within the datatype implementation.  A key-value type that uses [IPFS](http://ipfs.io/) is planned so distributed DVIDs could share data although at a higher latency due to peer-to-peer and lookup costs.  A FUSE interface for key-value type was working but not used for last year.  Lightweight authentication and authorization support planned using something like [password-less tokens](https://passwordless.net/).

**Scalable Storage Engine**: Although DVID may support polyglot persistence
(i.e., allow use of relational, graph, or NoSQL databases), we are initially focused on 
key­-value stores. DVID has an abstract key­-value interface to its swappable storage engine. 
We choose a key­-value interface because (1) there are a large number of high­-performance, open­-source 
implementations that run from embedded to clustered systems, (2) the surface area of the API is very 
small, even after adding important cases like bulk loads or sequential key read/write, and 
(3) novel technology tends to match key­-value interfaces, 
e.g., [Seagate's Kinetic Open Storage Platform](https://developers.seagate.com/display/KV/Kinetic+Open+Storage+Documentation+Wiki).
As storage becomes more log structured, the key-value API becomes a more natural fit.

Auto-migration of newly committed data from mutable to immutable store and concurrent reads of mutable/immutable data is on roadmap.

A key part of the DVID vision is the flexibility to choose storage engines and tradeoff speed, storage capacity, and cost.  By focusing on key-value stores, we have a variety of solutions.

![Spectrum of key-value stores](https://github.com/janelia-flyem/janelia-flyem.github.com/blob/master/images/kv-store-chart.png)

_Status:_ Currently built with [Basho-tuned leveldb](https://github.com/basho/leveldb) and
other leveldb variants have been tested successfully in past:
[Google's open source version](https://code.google.com/p/leveldb/) and
[HyperLevelDB](https://github.com/rescrv/HyperLevelDB).

[Google Cloud BigTable support was added by Ignacio Tartavull](https://github.com/janelia-flyem/dvid/pull/115) but not throughly tested. [Google Cloud Storage (similar to Amazon S3) backend was added by Steve Plaza](https://github.com/janelia-flyem/dvid/pull/121) and is currently used for [DVID Spark Services](https://github.com/janelia-flyem/DVIDSparkServices).  Use of a petabyte-capable immutable store (MongoDB for ordered indexing + Scality for object store) is being tested at Janelia.

RocksDB and/or ForestDB support is planned. In the past, [Lightning MDB](http://symas.com/mdb/) and also experimental use of 
[Bolt](https://github.com/boltdb/bolt) were tested, although neither were tuned to work as well as
the leveldb variants.  

Direct support of Seagate Kinetic drives via their [protobuf protocol](https://github.com/Seagate/kinetic-protocol) will be done if their platform reaches sufficient viability.

DVID allows assignment of different storage engines to each data type, data instance, and the global metadata (e.g., the DAG).  This allows you to use a smaller, fast/expensive storage like SSDs for frequently mutating labels while using read-optimized, larger storage for immutable image data.