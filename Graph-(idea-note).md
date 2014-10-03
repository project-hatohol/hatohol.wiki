# Graph
* Holizontal: Time range (Variable)
* Vertical: Value (CPU load, memory usage, etc)
* UI to change time range (+/- icon?)
* Should we create a drawing framework with low-layer components such as canvas tag.
    * I want to do so to understand the technologies well and have a room for flexibility.

# Required functions for drawing graph
* Read values with a specified time rage.
    * Parameters to query data
        * Host Name (or ID)
        * Time rage
        * Item ID
    * Binning in Hatohol server is needed. 
* Read Logs with a specified time range.
* Physical host machine and Hypervisor that run the target (virtual) machine.

# Survey

## Graph Libraries

### Requirements

* Compatible with GPLv2 or later
* Don't depend on external sites (Don't need internet access)

### JavaScript

* http://sixrevisions.com/javascript/20-fresh-javascript-data-visualization-libraries/
