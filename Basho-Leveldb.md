The [basho-tuned leveldb embedded database](https://github.com/basho/leveldb) is currently the default storage backend for DVID.  During a DVID build, the leveldb code is compiled and linked with the DVID Go language code.

The various leveldb options are set in the basholeveldb driver under the **storage** package.

The [*dvid-backup* utility](Backup) assumes a leveldb directory store, takes a snapshot of the immutable files after server shutdown, and rsyncs to a backup location.