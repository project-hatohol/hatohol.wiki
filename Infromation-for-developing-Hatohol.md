# OSs to build hatohol
Following Linux distributions are currently used. 
- Ubuntu 12.04 LTS (64bit)
- Ubuntu 14.04 LTS (64bit)
- CentOS 6.5 (x86_64)

# Depending Library
- GLib (EventLoop, helper functions)
- libsoup (To offer REST API and access to HTTP server)
- SQLite3
- MySQL
- STL (list, vector, map, set, ...)

# Hatohol components
## MLPL
Provides fundamental helper functions such as
Time, Concurrency (Semaphore, MutexLock...), Logging, String, etc.

## Hatohol Server
A daemon process that is in charge of the following functions.
- Gets data from monitoring servers such as Zabbix Server and Nagios.
This function  
- Stores obtained monitoring data to DB (SQLiet3).
- 

## Hatohol Frontend

## Arm Plugin
A process for getting data from monitoring servers