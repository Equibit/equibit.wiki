# Installation

## Windows binaries

* Download and unpack the [Windows binaries](https://github.com/Equibit/equibit/releases/download/v0.02.25/Equibit.Node.Windows.binaries.zip) to your local drive
* Optionally customize `data\equibit.conf` (see [Configuration](https://github.com/Equibit/equibit/wiki/EQB-Node-Configuration) for more details)
* Run `start-node.bat` to launch the Equibit node

When running the batch files under Windows 10, Windows Defender will likely popup a warning for an "unrecognized app". Click the "More info" followed by "Run anyway".

## Windows from source

* Install Visual Studio 2019 (Community Edition or higher)
* Create a directory to hold Equibit source directories - for example `source`
* Install vcpkg into `source\vcpkg` by following the instructions on the [vcpkg Github](https://github.com/microsoft/vcpkg)
* Install the packages that the Equibit node requires:
  * `vcpkg install boost:x64-windows-static`
  * `vcpkg install libevent:x64-windows-static`
  * `vcpkg install openssl:x64-windows-static`
  * `vcpkg install zeromq:x64-windows-static`
  * `vcpkg install berkeleydb:x64-windows-static`
  * `secp256k1:x64-windows-static`
* Clone LevelDB 1.22 from the Github repository (from the `source` directory):
  * `git clone --recurse-submodules https://github.com/google/leveldb.git`
  * `cd leveldb`
  * `git checkout 1.22`
* Build LevelDB 1.22:
  * `cmake -G "Visual Studio 16" -A x64`
  * Open leveldb.sln in Visual Studio
  * Change active solution configuration to Release
  * Change the runtime library configuration for the leveldb project from multi-threaded DLL to multi-threaded, so that static libraries will be generated
  * Build the leveldb project
* Clone and build the Equibit node (from the `source` directory):
  * `git clone https://github.com/Equibit/equibit`
  * If a different directory structure was used, edit `equibit\build_msvc\common.vcxproj` to set the paths for VCPkgDir and LevelDBDir
  * Open `build_msvc\equibit.sln` in Visual Studio
  * Optionally change the solution to the Debug configuration
  * Build the solution

The binaries will be generated in the `build_msvc\x64\Release` directory.

* Create a new directory for the node to run from
* Copy `equibitd.exe` and `equibit-cli.exe` from `build_msvc\x64\Release` into the new directory
* Create a `data` sub-directory
* Create a `equibit.conf` text file in `data`
* Follow the template in [Configuration](https://github.com/Equibit/equibit/wiki/EQB-Node-Configuration) for the content of this configuration file
* Run the Equibit node by executing `equibitd.exe -datadir=data`
* Optionally use the `equibit-cli.exe -datadir=data [command]` to run specific commands against the node. See [CLI Commands](https://github.com/Equibit/equibit/wiki/EQB-Node-CLI-Commands) for more information