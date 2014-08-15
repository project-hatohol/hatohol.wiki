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
+-------------+ +-------------+ +-------------+ Monitoring
|Fluentd      | |Fluentd      | |Fluentd      | target
|with plugins | |with plugins | |with plugins | nodes
+-------------+ +-------------+ +-------------+
collects,       collects,       collects,
selects and     selects and     selects and
pushes logs     pushes logs     pushes logs
|                     |               |
| secure connection   |               |
|                     |               |
\/                    \/              \/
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
|Fluentd             | AMQP producer node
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
|Fluentd             | AMQP producer node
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

This section describes about the following architectures:

  - Monitoring target nodes only architecture
  - Monitoring target nodes + AMQP producer node architecture
  - Monitoring target nodes + log select nodes + AMQP producer node architecture

They are architectures described in the previous section.

In this section, we assume that all nodes use CentOS 6.

### Monitoring target nodes only architecture

In monitoring target nodes only architecture, you need to set up the
following node types:

  - AMQP broker
  - Hatohol HAPI JSON
  - Monitoring target nodes

The following subsections describe about how to set up each node
type.

#### AMQP broker

TODO

You need to install RabbitMQ...

    % sudo -u rabbitmq -H /usr/sbin/rabbitmqctl add_user hatohol hatohol-password
    % sudo -u rabbitmq -H /usr/sbin/rabbitmqctl add_user fluentd fluentd-password
    % sudo -u rabbitmq -H /usr/sbin/rabbitmqctl add_vhost hatohol
    % sudo -u rabbitmq -H /usr/sbin/rabbitmqctl set_permissions -p hatohol hatohol '^gate\..*' '' '.*'
    % sudo -u rabbitmq -H /usr/sbin/rabbitmqctl set_permissions -p hatohol fluentd '^gate\..*' '.*' ''

Configure for SSL...

- URI for Hatohol HAPI JSON: amqps://hatohol:hatohol-password@xxx.xxx.xxx.xxx/hatohol
- URI for Fluentd: amqps://fluentd:fluentd-password@xxx.xxx.xxx.xxx/hatohol

#### Monitoring target nodes

TODO

You need to set up Fluentd on all monitoring target nodes.

Fluentd recommends to install ntpd to use valid timestamp.

See also:
[Before Installing Fluentd | Fluentd](http://docs.fluentd.org/articles/before-install)

Install and run ntpd:

    % sudo yum install -y ntp
    % sudo chkconfig ntpd on
    % sudo service ntpd start

Install and run Fluentd:

    % curl -L http://toolbelt.treasuredata.com/sh/install-redhat.sh | sh
    % sudo chkconfig td-agent on
    % sudo service td-agent start

Note: td-agent is a Fluentd distribution provided by Treasure Data,
Inc.. Td-agent provides init script. So it is suitable for server use.

