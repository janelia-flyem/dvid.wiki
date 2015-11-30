# Using BigTable as Backend
_(in development)_

## Installation

To enable BigTable support when building DVID, include 'bigtable' in the DVID_BACKEND flag as in:

    cmake -DDVID_BACKEND="bigtable" -DBUILDEM_DIR=$BUILDEM_DIR ..

## Start BigTable Cluster
(requires a google account and a billable project)

Start a BigTable cluster on google: [directions](https://cloud.google.com/bigtable/docs/creating-cluster)

Record the cluster name, the project the cluster is under, and the zone.

## Configure DVID

Point to the BigTable cluster by modifying the DVID toml configuration file.  Here is a sample TOML that will cause DVID to run on port 80 and will point to a BigTable cluster called "nameofcluster" in a project "nameofproject" that is running in zone "us-central1-c".

    [server]
    httpAddress = "0.0.0.0:8000"
    rpcAddress = "0.0.0.0:8001"
    webClient = "/usr/local/dvid-console"
    # How new data instance ids are generated.
    # Is one of "random" or "sequential".  If "sequential" can set "start_instance_id" property.
    instance_id_gen = "sequential"
    instance_id_start = 100  # new ids start at least from this.
    [logging]
    logfile = "/tmp/logs/dvid.log"
    max_log_size = 500 # MB
    max_log_age = 30   # days
    [store]  
    # if no store.metadata is provided, it defaults to store.mutable configuration
    [store.mutable]
        engine = "bigtable"
        project = "nameofproject"
        cluster = "nameofcluster"
        table = "mutable"
        zone = "us-central1-c" 


## Permissions

