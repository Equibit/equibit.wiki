# Configuration

The Equibit node supports a number of different configuration options. An exhaustive list of these options can be found by running `equibitd --help` on the command line. This page documents a few of the more important and useful options.

* `-datadir=[data directory]`: **Recommended** Specifies the directory that will contain the node's configuration and data files. See the Configuration File section below.
* `-printtoconsole`: Will emit the debug log messages on the command line instead of writing to `[data]\debug.log`

## Configuration File

The Equibit node can use a file to specify options so that they do not have to be provided on the command line for the node. Refer to the `--help` output from the node for the definition of each option.

This file must be called `equibit.conf` and be placed into the data directory specified using the `-datadir=[data directory]` command line parameter.

Suggested template for `equibit.conf`
```
rpcuser=equibit
rpcpassword=equibit
rpcallowip=0.0.0.0/0
uacomment=anon-node

server=1
txindex=0
rest=1
listen=1
logtimemicros=1
debug=1
debugexclude=libevent
debugexclude=leveldb
debugexclude=tor
keypool=1
discover=1
mocktime=0
```