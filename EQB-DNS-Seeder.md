# Installation

## Ubuntu from source

To run natively on Ubuntu you will have to build from source. If you're comfortable with git and build tools you should be good to go.

* Install pre-requisite tools
  * `sudo apt-get install build-essential`
* Install required Boost libraries
  * `sudo apt-get install libboost-system-dev libboost-filesystem-dev libboost-chrono-dev libboost-program-options-dev libboost-test-dev libboost-thread-dev`
* Install additional required libraries
  * `sudo apt-get install libssl-dev`
* Run `git clone https://github.com/Equibit/equibit-seeder.git`
* cd to `equibit-seeder`
* Run `make`

# Running the DNS Seeder

Choose a domain or subdomain that will be the hostname for the dns seed. For example: `dnsseed.myequibit.org`

Create an A record in the DNS entries for this hostname with the address of the machine or container that will be running the dns seeder service.

On the machine or container, run dnsseed as follows:

`$ ./dnsseed -h dnsseed.myequibit.org -n 1.2.3.4 -m noreply@myequibit.org`

* -h: The DNS name that the DNS server will respond to. Should match the hostname set up to point to the seeder.   
* -n: The IP address of the DNS server
* -m: The email address that the seeder will use to report SOA records.

## Running as non-root

Typically, you'll need root privileges to listen to port 53 (name service).

One solution is using an iptables rule (Linux only) to redirect it to a non-privileged port:

`$ iptables -t nat -A PREROUTING -p udp --dport 53 -j REDIRECT --to-port 5353`

If properly configured, this will allow you to run dnsseed in userspace, using the -p 5353 option.

## Disabling existing DNS servers

Because this service is running a DNS server on the standard DNS port, it is important to disable any existing DNS services before this service is run. Ubuntu distributions already run a DNS server, so it will not be possible to run a secondary DNS server without stopping the existing DNS server. Use the following instructions to stop the built-in DNS server:

1. Stop the resolved service `sudo systemctl stop systemd-resolved`
2. Edit `/etc/systemd/resolved.conf` and make the following changes:
3. Set an explicit external DNS server to use. For example: `DNS=8.8.8.8`
4. Disable the stub listener: `DNSStubListener=no`
5. Save the changes
6. Apply the symlink to the new resolved.conf file: `sudo ln -sf /run/systemd/resolve/resolv.conf /etc/resolv.conf`

Sourced from https://medium.com/@niktrix/getting-rid-of-systemd-resolved-consuming-port-53-605f0234f32f