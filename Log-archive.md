This document describes how to construct log archive system with Hatohol.

"The log archive system" means "log archive system with Hatohol".

## Motivation

Some users (such as carriers) need to keep old logs.

Zabbix stores logs into RDBMS. It is not efficient because stored logs
aren't used in most cases. If the stored logs are used only when
something important accident is occurred.

Logs are large size data. Storing logs to RDBMS is high cost for CPU,
network, I/O and disk space.

The log archive system also provides [[Log search]] system integration
to support searching archived logs.

Hatohol uses [Fluentd](http://www.fluentd.org/) for better log archive
system.

## Architecture

The log archive system focuses on "archived logs aren't used in most
cases". The log archive system doesn't store logs to RDBMS. The log
archive system just stores logs to file system.

The same logs are stored into two or more nodes to be protected from
data lost.

The log archive system introduces "log routing nodes" that copies logs
and distributes logs to suitable "log archive nodes".

"log routing nodes" cluster will not be changed. But "log archive
nodes" cluster will be changed. "log archive nodes" will be increased
to store new logs.

If monitoring target nodes should know about "log archive nodes",
monitoring target node's configurations are needed to be
changed. There are many monitoring target nodes. So changing
monitoring target node's configurations is bother.

With "log routing nodes", monitoring target nodes just need to know
about "log routing nodes". "log routing nodes" cluster isn't
changed. So monitoring target node's configurations are also not
changed.

Users just maintain "log routing nodes" and "log archive nodes". Users
don't need to maintain monitoring target node's configurations
frequency.

Here is the log archive system:

```text
+-------------+ +-------------+ +-------------+ Monitoring
|Fluentd      | |Fluentd      | |Fluentd      | target
+-------------+ +-------------+ +-------------+ nodes
collects and    collects and    collects and
forwards logs   forwards logs   forwards logs
|                     |               |
| secure connection   |               |
|                     |               |
\/                    \/              \/
+-------------+ +-------------+
|Fluentd      | |Fluentd      | Log routing nodes
+-------------+ +-------------+
copies and      copies and
distributes     distributes
logs            logs
|             \       |     \
| secure connection   |      \
|               \     |       \
\/              _\|   \/      _\|
+-------------+ +-------------+ +-------------+
|Fluentd      | |Fluentd      | |Fluentd      | Log archive nodes
+-------------+ +-------------+ +-------------+
store logs      store logs      store logs
```

## How to set up

You need to set up the following node types:

  * Log archive node
  * Log routing node
  * Monitoring target node

The following subsections describe about how to set up each node type.

### Log archive node

TODO

### Log routing node

TODO

### Monitoring target node

TODO
