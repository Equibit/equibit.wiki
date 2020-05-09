# Installation

## Windows binaries

* Download and unpack [equibit-miner.7z](https://www.dropbox.com/s/8gmti149l9h0nbp/equibit-miner.7z?dl=0) to your local drive

Note. These pre-compiled binaries are often flagged as a threat by anti-virus software because bfgminer (on which the Equibit miner is based) is often used by Trojans to perform Bitcoin mining on compromised machines. The anti-virus software flags the bfgminer code instead of the actual Trojan.

## Windows from source

_To be documented_ 

# Mining

These instructions assume that a local Equibit node is running on the machine that will be mining.

* Create a mining address in your wallet
  * `equibit-cli -datadir=data getnewaddress EQBminer bech32`
* Start the miner for GPU mining
  * `bfgminer -u equibit -p equibit --generate-to [mining address] -D -o http://localhost:8330/ --no-default-config -S opencl:auto --no-longpoll`
* Alternatively, start the miner to mine on all available resources:
  * `bfgminer -u equibit -p equibit --generate-to [mining address] -D -o http://localhost:8330/ --no-default-config -S auto --cpu-threads 4 --no-longpoll`