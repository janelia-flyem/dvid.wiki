(Updated for refactor branch, soon to be merged into master...)

In this example, we'll initialize a new datastore, create grayscale data,
load some images, and then use a web browser to see the results.  Although this demo
uses the command line, in the near future we'll likely deprecate all command line
interaction (save *create*, *repair*, and *serve* commands) and force interaction
through HTTP requests.

### Getting help

If DVID was installed correctly, you should be able to ask dvid for help:

    % dvid help

### Create the datastore

Depending on the storage engine, DVID will store data into a directory.  We must initialize
the datastore by specifying a datastore directory.

    % dvid create /path/to/datastore/dir

### Start the DVID server

The "-verbose" option lets you see how DVID is processing requests.

    % dvid -verbose serve /path/to/datastore/dir

If dvid wasn't compiled with a built-in web client, you'll see some complaints and ways you can 
specify a web client.  For our purposes, though, we don't need the web console for this simple
example.  We will be accessing the standard HTTP API directly through a web browser.

Open another terminal and run "dvid help" again.  You'll see more information because dvid can
detect a running server and describe the data types available.  You can also ask for just the
data types supported by this DVID server:

    % dvid types

### Create a new repository (repo)

One DVID server can manage different repositories (repos), each of which correspond to a set of
possibly versioned data in a consistent coordinate system.   We think of a repo as all the data
associated with a particular alignment of images.  If the underlying image data is changed
dramatically, e.g., through realignment, warping, etc, it should be given a separate repo.
We create a new repo like so:

    % dvid repos new Dataset1 "Dataset for testing DVID use"

A hexadecimal string will be printed in response.  Repos are identified by the global UUID of
its root version, usually printed and read in hexadecimal format (e.g., "c78a0").
When supplying a UUID, you only need enough letters to uniquely identify the UUID within that
DVID server.  For example, if there are only two repos, each with only one version, and the root
versions for each repo are "c78a0..." and "da0a4...", respectively, then you can uniquely specify
the repos using "c7" and "da".  (We might use one letter, but generally two or more letters 
are better.)

    % dvid types
    
Entering the above command will show the new repo but there are no data under it.

### Create new data for a repo

We can create an instance of a supported data type for the new repo:

    % dvid repo c7 new uint8blk grayscale

Replace "c7" with the first two letters of whatever UUID was printed when you created a new repo.
You can also see the UUIDs for repos by using the "dvid types" command.

After adding new data, you can see the result via the "dvid types" command.  It will show new data
named "grayscale" that is of uint8blk data type.  DVID allows a variety of data types, each
implemented by some code that determines that data type's commands, HTTP API, and method of storing
and retrieving data.  The data type implementation is uniquely identified by the URL of that
implementation's package or file.

### Get data type-specific help

Since each data type has its own set of commands and HTTP API, we need to know what's available
from each type:

    % dvid types uint8blk help

The above asks the uint8blk data type implementation for its usage.  In the next step, we will
use the "load local" command described in the help response.

### Loading some sample data

Download a 
[small stack of grayscale images from github](https://github.com/janelia-flyem/sample-grayscale).

You can either clone it using git or use the "Download ZIP" button on the right.  Once you've downloaded
that 250 x 250 x 250 grayscale volume, enter the following:

    % dvid node c7 grayscale load 100,100,2600 "/path/to/sample/*.png"

### DVID API Documentation
Remember that the DVID API documentation can be found (using a browser) at: 

   ⋅⋅⋅ [IP address of DVID]:8888/api/help.