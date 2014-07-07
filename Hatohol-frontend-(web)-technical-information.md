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
    * Callers can specify the error callback handler.

## HatoholReplyParser