A Signal is a special object returned by the Connect method of an [Event](https://github.com/PysephRBX/RBXConnection/wiki/Signal-API) ([Signal](https://github.com/PysephRBX/RBXConnection/wiki/Signal-API)). This is used primarily to disconnect a listener from an [Event](https://github.com/PysephRBX/RBXConnection/wiki/Signal-API).

# Properties
### _[bool]()_ **Connection.Connected**
Describes whether or not the connection is still alive.
This will become false if connection:Disconnect() is called.

# Functions
### _[void]()_ **Connection:Disconnect** ()
Disconnects the connection from the event.