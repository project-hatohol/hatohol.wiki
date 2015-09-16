Data: 2015/09/16 20:00

## Setting
* Machine1
  * OS: CentOS7
  * Components
    * Hatohol server
      * events-statistics-system-wide-4 (3b5de1868da2e)
    * serverRabbitMQ
    * MariaDB
  * OpenStack instance
    * # of CPUs: 4
    * bogomips: 6983.82
    * Memory: 8GB
* Machine2
  * OS: Ubuntu 15.04
  * Component: events_generator.py

## Result
* Event generation rage
  * approx. 310 events/sec.
* Event record rate
  * approx. 35 events/sec.