# Installation

## Ubuntu from source
To run natively on Ubuntu you will have to build from source. If you're comfortable with git and build tools you should be good to go.

* Install pre-requisite tools
  * `sudo apt-get install build-essential libtool autotools-dev automake pkg-config bsdmainutils python3`
* Install required Boost libraries
  * `sudo apt-get install libboost-system-dev libboost-filesystem-dev libboost-chrono-dev libboost-program-options-dev libboost-test-dev libboost-thread-dev`
* Install required additional libraries
  * `sudo apt-get install libssl-dev libevent-dev libdb-dev libdb++-dev libminiupnpc-dev libzmq3-dev`
* Run `git clone https://github.com/Equibit/equibit`
* cd to `equibit`
* Run `./autogen.sh`
* Run `./configure` to configure the project. See the Configure Options section below for optional configuration parameters.
* Run `make`
* Optionally run `make install` to copy the binaries into OS directories.

## Ubuntu service

Most likely you will want to automatically start the node when the machine boots. The Ubuntu systemctl service can be used to easily provide this capability. A sample service file and start script has been created in the repository.

* Copy the `src/equibitd` and `src/equibit-cli` binaries from the `src` folder to a new folder (eg. `equibit-node`). This step is optional if you used make install.
* Copy the `start-node.sh` script into this folder.
* Edit `start-node.sh` to point to the data directory created with the Equibit configuration file. See [Configuration](https://github.com/Equibit/equibit/wiki/EQB-Node-Configuration).
* Give `start-node.sh` execute permissions: `chmod +x ./start-node.sh`
* Copy the sample service definition file into the service definition directory: `sudo cp ./equibit-node.service /etc/systemd/system`
* Edit the User, WorkingDirectory and ExecStart settings in the service definition file to point to the node directory.
* Run `sudo systemctl enable equibit-node.service` to enable the service.
* Run `sudo systemctl start equibit-node` to start the node.

**Note. It is not recommended to run the Equibit node as root. Create a new user to run the service or run under an existing user.**

## Configure Options

`./configure` can be provided with different parameters to control the resulting build.

* Build without wallet functionality: `--disable-wallet`
* Reduce memory consumption for GCC: `CXXFLAGS="--param ggc-min-expand=1 --param ggc-min-heapsize=32768"`