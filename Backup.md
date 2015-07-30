DVID has a bundled backup program: **dvid-backup**.  For the current embedded basho-tuned leveldb, there is no hot backup option.  So _**DVID must be halted very briefly**_ (typically less than 10 seconds) while dvid-backup runs.

    % dvid-backup -delete  /path/to/my/db/dir  /path/to/backup/dir

The **dvid-backup** command works in two stages.  First, it copies all the mutable files at the top of the leveldb directory, then it creates hard links to the immutable files.  This will only take a few seconds, **dvid-backup** exits and you can restart DVID immediately.  The **dvid-backup** program will also start rsync in the background, copying the bulk of the immutable data that is kept alive via the hard links.