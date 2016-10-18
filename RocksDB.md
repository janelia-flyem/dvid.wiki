_(planned)_

[RocksDB](http://rocksdb.org/) builds on the original LevelDB code base and is currently the storage backend of choice for Go distributed databases like [CockroachDB](https://www.cockroachlabs.com/) and [DGraph](http://dgraph.io/).  DVID might move to RocksDB as its default storage system pending benchmarks and testing due to its large developer community, although the Basho-tuned leveldb is working well for us.
