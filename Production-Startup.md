The [Simple Example](Simple-Example) was the simplest way to start a basic DVID.  When using DVID for non-trivial reasons, you should tailor a config.toml file and specify it when starting the server:

    % nohup dvid -config=/data/config.toml -webclient=/path/to/dvid-console serve /data/dbs/mydb >> /data2/logs/dvid.log &

Several points can be made about the above server startup command:

* You can use "nohup" to manually start the server but have it continue even if the admin user logs out.  The serve command can also be added as a service if you want automatic startup.
* The config.toml lets you customize a number of features in DVID and will be required for more advanced future installs, e.g., when DVID supports different mutable and immutable stores, so a single "database" directory is no longer sufficient.
* The DVID web console code is specified using the "webclient" option.  This typically points to the static website code for DVID admin, etc.  Janelia currently uses [this DVID console](https://github.com/janelia-flyem/dvid-console).
* The standard output and error for the serve command is appended to the log file that we also have in our config.toml (see below).  We do this so any stack dump or error is in somewhat the same order as our other time-stamped logging.
* Note that we try to send logging data to a different drive system than the database itself (/data vs /data2, assuming these are mounted to different drive systems).  This will decrease contention on drives between logging and actual database requests.

* The -http= option allows for binding to unique IP addresses. This is crucial for hosting on cloud services such as AWS.

### Configuration via TOML file

DVID configuration is specified in a [TOML](https://github.com/toml-lang/toml) file.  It's an easily readable configuration format that maps unambiguously to a hash table.  There is an [example configuration file](https://github.com/janelia-flyem/dvid/blob/master/config.example.toml) that comes with DVID source code.

A filled-in example might look like this:

    [server]
    # Who to send email in case of panic
    notify = ["foo@someplace.edu"]
    
        [server.logging]
        logfile = "/data2/logs/dvid.log"
        max_log_size = 500 # MB
        max_log_age = 30   # days

        # Email server to use for notifications and server issuing email-based authorization tokens.
        [server.email]
        username = "admin@foo.org"
        password = ""
        server = "23.10.4.100"

If there is a catchable panic, the DVID server will try to email an admin and continue on.  Here's an example email you'll hopefully never receive but could be useful during debugging new features:

    Subject: DVID panic report
    Date: Friday, July 17, 2015 at 3:19:06 PM Eastern Daylight Time From: admin@foo.org
    To: DVID admin
    
    Panic detected on request c06u27.int.janelia.org/67bmYZ78V0-10888375: runtime error: index out of range
    IP: 10.8.1.45:64608, URL: /api/node/ee7dc/annotations/keyrange/0
    Stack trace:
    goroutine 17099711 [running]: github.com/janelia-flyem/dvid/server.func·005()
    /groups/flyem/home/katzw/work/go/src/github.com/janelia-flyem/dvid/server/web.go:399 +0xd6 github.com/janelia-flyem/dvid/datatype/keyvalue.(*Data).ServeHTTP(0xc2081dc648, 0xc2081a1760, 0x20, 0xc215091788, 0x7f2504847080, 0xc2082904b0, 0xc20bd41110)
    /groups/flyem/home/katzw/work/go/src/github.com/janelia- flyem/dvid/datatype/keyvalue/keyvalue.go:430 +0x2143 github.com/janelia-flyem/dvid/server.func·009(0x7f2504847080, 0xc2082904b0, 0xc20bd41110)
    /groups/flyem/home/katzw/work/go/src/github.com/janelia-flyem/dvid/server/web.go:536 +0x649 net/http.HandlerFunc.ServeHTTP(0xc2243fda00, 0x7f2504847080, 0xc2082904b0, 0xc20bd41110)
    ...
    created by net/http.(*Server).Serve
    /opt/buildem/src/golang-1.4.2/src/net/http/server.go:1751 +0x35e
    
    Sincerely,
    DVID at c06u27.int.janelia.org