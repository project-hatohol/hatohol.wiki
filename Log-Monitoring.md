# Log Monitoring

This document describes how to construct log monitoring system with Hatohol.

## Motivation

Zabbix's log monitoring feature has the following problems:

  - High CPU usage because all logs collected by Zabbix agent are
    evaluated on Zabbix server.
  - High database load for processing many logs.
  - Zabbix agent sends logs to Zabbix server on non secure connection.

Hatohol uses [Fluentd](http://www.fluentd.org/) for better log monitoring system.

## Architecture

Project Hatohol develops a Fluentd plugin [Hatohol output plugin](https://github.com/project-hatohol/fluent-plugin-hatohol). It pushes received messages to AMQP broker. Hatohol [HAPI JSON](HAPI JSON) pulls messages from AMQP broker and registers each message as an event. Hatohol HAPI JSON uses [RabbitMQ](http://www.rabbitmq.com/) as AMQP broker.

Zabbix uses Zabbix agent to collect logs. Hatohol uses Fluentd plugins to collect logs. For example, Hatohol uses [tail input plugin](http://docs.fluentd.org/articles/in_tail) for collecting Apache logs.

Zabbix agent sends logs on non secure connection. If you want to use secure connection, you need to create a secure tunnel by [stunnel](https://www.stunnel.org/) by hand. Hatohol can use secure connection for sending logs by [secure_forwared input/output plugin](https://github.com/tagomoris/fluent-plugin-secure-forward).

Zabbix monitors logs on Zabbix server. Hatohol monitors logs on Fluentd with some Fluentd plugins. For example, Hatohol uses [grep output plugin](https://github.com/sonots/fluent-plugin-grep) for selecting target log by regular expression.

You can't select log monitoring system architecture with Zabbix. You always need to select logs on Zabbix server.

Here is the log monitoring system architecture with Zabbix:

```text
+------------+ Monitoring
|Zabbix agent| target
+------------+ node
collects and sends logs
|
| non secure connection
|
\/
+-------------+
|Zabbix server|
+-------------+
receives logs and selects target logs by keywords
```

You can select log monitoring system architecture from some architecture patterns with Hatohol. Because Fluentd supports forwarding logs.

Here is the simplest log monitoring architecture with Hatohol:

```text
+-------------+ Monitoring
|Fluentd      | target
|with plugins | node
+-------------+
collects, selects and pushes logs
|
| secure connection
|
\/
+--------+
|RabbitMQ|
+--------+
|
| secure connection
|
\/
+---------+
|Hatohol  |
|HAPI JSON|
+---------+
pull logs
```

Here is a log monitoring system architecture with Hatohol for system that each monitoring target node has idle CPU:

```text
+-------------+ +-------------+ +-------------+ Monitoring
|Fluentd      | |Fluentd      | |Fluentd      | target
|with plugins | |with plugins | |with plugins | nodes
+-------------+ +-------------+ +-------------+
collects,       collects,       collects,
selects and     selects and     selects and
forwards logs   forwards logs   forwards logs
|                     |               |
| secure connection   |               |
|                     |               |
\/                    \/              \/
+--------------------+
|Fluentd             |
|with Hatohol plugin |
+--------------------+
receives all selected logs and pushes them
|
| secure connection
|
\/
+--------+
|RabbitMQ|
+--------+
|
| secure connection
|
\/
+---------+
|Hatohol  |
|HAPI JSON|
+---------+
pull logs
```

Here is a log monitoring system architecture with Hatohol for system that each monitoring target node doesn't have idle CPU:

```text
+-------------+ +-------------+ +-------------+ Monitoring
|Fluentd      | |Fluentd      | |Fluentd      | target
|with plugins | |with plugins | |with plugins | nodes
+-------------+ +-------------+ +-------------+
collects and    collects and    collects and
forwards logs   forwards logs   forwards logs
|                     |               |
| secure connection   |               |
|                     |               |
\/                    \/              \/
+-------------+ +-------------+
|Fluentd      | |Fluentd      | Log select nodes
|with plugins | |with plugins |
+-------------+ +-------------+
selects and     selects and
forwards logs   forwards logs
|                     |
| secure connection   |
|                     |
\/                    \/
+--------------------+
|Fluentd             |
|with Hatohol plugin |
+--------------------+
receives all selected logs and pushes them
|
| secure connection
|
\/
+--------+
|RabbitMQ|
+--------+
|
| secure connection
|
\/
+---------+
|Hatohol  |
|HAPI JSON|
+---------+
pull logs
```

## How to set up

TODO

## How to configure

TODO
