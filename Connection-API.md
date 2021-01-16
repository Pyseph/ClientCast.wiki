A [Connection](https://github.com/PysephRBX/ClientCast/wiki/Connection-API/#) is a special object returned by the Connect method of an [Event](https://github.com/PysephRBX/RBXConnection/wiki/Signal-API) ([Signal](https://github.com/PysephRBX/RBXConnection/wiki/Signal-API)). This is used primarily to disconnect a listener from an [Event](https://github.com/PysephRBX/RBXConnection/wiki/Signal-API).

# Properties
### _[bool]()_ **[Connection](https://github.com/PysephRBX/ClientCast/wiki/Connection-API/#).Connected**
Describes whether or not the [Connection](https://github.com/PysephRBX/ClientCast/wiki/Connection-API/#) is still alive.
This will become false if [Connection](https://github.com/PysephRBX/ClientCast/wiki/Connection-API/#):Disconnect() is called.

# Functions
### _[void]()_ Signal:Disconnect ()
Disconnects the [Connection](https://github.com/PysephRBX/ClientCast/wiki/Connection-API/#) from the [Event](https://github.com/PysephRBX/RBXConnection/wiki/Signal-API).