# Abstract
HAPI (Hatohol Arm Plugin Interface) is a next generation framework for 'Arm', which is a part of Hatohol server to gather monitoring information from monitoring servers such as Zabbix and Nagios.

# Requirements
* Can be created w/o modification of Hatohol itself.
* Support both pull and push ways.
* Can be placed both at a local computer (on which Hatohol server is running) and remote one.
* When it's in a local computer, an efficient data transfer way such as SHM should be used.
* Authentication mechanism.
* Can be written by not only C/C++ but also Lightweight Languages (such Python and Ruby).


# Design (WIP)
* A plugin instance works as a different process from a Hatohol server.
* The interface is based on a socket.
* Hatohol server use 2 ports.
  1. non-encrypted data stream mainly for plugins on a local machine.
  2. TLS/SSL-based encrypted data stream for plugins on remote computers.