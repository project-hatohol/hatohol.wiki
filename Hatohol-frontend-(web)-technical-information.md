# Overall picture
![](https://raw.githubusercontent.com/project-hatohol/hatohol/master/doc/pics/hatohol-client-structure.png)

# Dialogs
![](https://raw.githubusercontent.com/project-hatohol/hatohol/master/doc/pics/hatohol-client-dialogs.png)

# Objects
## HatoholConnector
* calls a Hatohol REST API in conjunction with the session ID. 
* shows a login dialog if a browser doesn't have a session ID.
* parses the response.
    * show a login dialog if the error code is HTERR_NOT_FOUND_SESSION_ID.
        * store the obtained session ID to SessionManager.
    * A caller can specify the custom parser and the error callback handler.
* shows a message box on connection errors and HTTP errors (such as 404)

## HatoholReplyParser
* parses the common header of response.
    * apiVersion
    * errorCode  
* translates an error code into the corresponding message.
* can be used as the base object for the custom parser. 

## HatoholMonitoringView
