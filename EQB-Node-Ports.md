# Equibit Port Numbers

## Mainnet

The Equibit network uses the following port numbers for communication on the mainnet.

* **UDP 8331**: Peer-to-peer communications port
* **UDP 8330**: RPC communication port between node and CLI client 

## Firewall rules

When running a public node, open the main communications port for incoming connections and ensure that `listen=1` and `server=1` is set in the node `equibit.conf` file.

**For security reasons, do not open the RPC port to the WAN**