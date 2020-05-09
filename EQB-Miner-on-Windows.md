# Installation

## Windows binaries

* Download and unpack the [Windows binaries](https://github.com/Equibit/equibit/releases/download/v0.02.25/Equibit.Miner.Windows.binaries.7z) to your local drive

Note. These pre-compiled binaries are often flagged as a threat by anti-virus software because bfgminer (on which the Equibit miner is based) is often used by Trojans to perform Bitcoin mining on compromised machines. The anti-virus software flags the bfgminer code instead of the actual Trojan.

## Windows from source

* Install MinGW including these packages
  * mingw-developer-toolkit
  * mingw32-base
  * mingw-gcc-g++
  * msys-base
  * mingw32-pthreads-w32 (dev)
  * mingw32-libpdcurses (dev)
  * mingw32-pdcurses (bin)
  * msys-libopenssl (dev)
* Download [YASM](http://yasm.tortall.net/Download.html) and copy the `yasm.exe` to `C:\MinGW\bin`
* Download [uthash](http://troydhanson.github.io/uthash/) and copy the contents of `uthash-master/src` into `C:\MinGW\include`
* Install pkg-config
* Download, compile and install [curl](https://curl.haxx.se/) from source
* Download, compile and install [libjansson](http://www.digip.org/jansson/releases/)
* Run `git clone https://github.com/Equibit/bfgminer.git`
* cd to `bfgminer`
* Run `./autogen.sh`
* Configure the project
  * If you want CPU-only mining, run: `sh reconfigure-cpu.sh`
  * If you want GPU-only mining, run: `sh reconfigure-gpu.sh`
  * If you want both CPU and GPU mining, run: `sh reconfigure-combo.sh`
* Run `make`

The following files are required to run the Equibit miner and should be copied from the bfgminer repository and `C:\MinGW\bin`:
```
bfgminer.exe
keccak.cl
libbase58-0.dll
libblkmaker-0.1-8.dll
libblkmaker_jansson-0.1-8.dll
libcrypto-1_1.dll
libcurl.dll
libgcc_s_dw2-1.dll
libjansson-4.dll
libpdcursesw.dll
libssl-1_1.dll
pthreadGC-3.dll
```

For additional assistance, refer to [windows-build.txt](https://github.com/Equibit/bfgminer-eqb/blob/master/windows-build.txt) or the latest windows-build.txt file in the bfgminer repository.

# Mining

These instructions assume that a local Equibit node is running on the machine that will be mining.

* Create a mining address in your wallet
  * `equibit-cli -datadir=data getnewaddress EQBminer bech32`
* Start the miner for GPU mining
  * `bfgminer -u equibit -p equibit --generate-to [mining address] -D -o http://localhost:8330/ --no-default-config -S opencl:auto --no-longpoll`
* Alternatively, start the miner to mine on all available resources:
  * `bfgminer -u equibit -p equibit --generate-to [mining address] -D -o http://localhost:8330/ --no-default-config -S auto --cpu-threads 4 --no-longpoll`