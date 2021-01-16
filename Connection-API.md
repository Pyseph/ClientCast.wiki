A Signal is a special object returned by the Connect method of an Event (Signal). This is used primarily to disconnect a listener from an Event.

# Properties
### _[bool]()_ **Connection.Connected**
Describes whether or not the connection is still alive.
This will become false if connection:Disconnect() is called.

# Functions
### _[void]()_ **Connection:Disconnect** ()
Disconnects the connection from the event.