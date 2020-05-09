# Installation

## Ubuntu from source

To run natively on Ubuntu you will have to build from source. If you're comfortable with git and build tools you should be good to go.

* Install pre-requisite tools
  * `sudo apt-get install build-essential libtool autotools-dev automake pkg-config bsdmainutils python3`
* Install required libraries
  * `sudo apt-get install libssl-dev uthash-dev libjansson-dev libcurl4-openssl-dev libncursesw5-dev`
* Run `git clone https://github.com/Equibit/bfgminer.git`
* cd to `bfgminer`
* Run `./autogen.sh`
* Configure the project
  * If you want CPU-only mining, run: `sh reconfigure-cpu.sh`
  * If you want GPU-only mining, run: `sh reconfigure-gpu.sh`
  * If you want both CPU and GPU mining, run: `sh reconfigure-combo.sh`
* Run `make`

# Mining

These instructions assume that a local Equibit node is running on the machine that will be mining.

* Create a mining address in your wallet
  * `equibit-cli -datadir=data getnewaddress EQBminer bech32`
* Start the miner for GPU mining
  * `bfgminer -u equibit -p equibit --generate-to [mining address] -D -o http://localhost:8330/ --no-default-config -S opencl:auto --no-longpoll`
* Alternatively, start the miner to mine on all available resources:
  * `bfgminer -u equibit -p equibit --generate-to [mining address] -D -o http://localhost:8330/ --no-default-config -S auto --cpu-threads 4 --no-longpoll`