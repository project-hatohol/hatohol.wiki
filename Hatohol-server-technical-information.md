# Block diagram
![](https://raw.githubusercontent.com/project-hatohol/hatohol/master/doc/pics/hatohol-server-structure.png)

# Classes
## FaceRest
An interface to get unified data and configure Hatohol itself.

## ArmZabbixAPI, ArmNagiosNDOUtils
A component to get monitoring data from monitoring servers such as Zabbix server. 

## DBAgent
* A base class to access DBs
* Actual Subclassess: DBAgentMySQL and DBAgentSQLite3

## DBClient
* The subclasses do the following things
    * Provides C++ like API to access data in DB.
    * manages one or more tables on DB.
    * Convert data format: list<struct xxx> or vector<struct xxx> <==> ItemTable.

## ItemTable and ItemGroup
![](https://raw.githubusercontent.com/project-hatohol/hatohol/master/doc/pics/item-table.png)

## ItemData
* A virtual base class to handle various type of value with the same interfaces.
* Implemented subclasses:
    * ItemInt
    * ItemBool
    * ItemString
    * ItemDouble
    * ItemUint64
* ItemData
 