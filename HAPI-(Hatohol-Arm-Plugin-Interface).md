# Abstract
HAPI (Hatohol Arm Plugin Interface) is a next generation framework for 'Arm', which is .

# Requirements
* Can be built w/o modification of Hatohol itself.
* Support both pull and push ways.
* Can be placed both at a local computer and remote one.
* When it is placed at a local computer, an efficient communication way such as SHM should be used.
* Can be written by Lightweight Languages (such Python and Ruby).

# Design (WIP)
* A plugin instance works as a different process from a Hatohol server.
* The interface based on a socket.