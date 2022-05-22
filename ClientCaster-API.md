# Properties

### ``[Read-Only]``() _[RaycastParams](https://developer.roblox.com/en-us/api-reference/datatype/RaycastParams)_ RaycastParams
Returns the ``ClientCaster``'s set [RaycastParams](https://developer.roblox.com/en-us/api-reference/datatype/RaycastParams).

### ``[Read-Only]``() _[Boolean](https://developer.roblox.com/en-us/articles/Boolean)_ Debug
Returns whether the ``ClientCaster`` object has debug mode enabled, visualizing the ``ClientCaster``'s rays.

### ``[Read-Only]``() _[Boolean](https://developer.roblox.com/en-us/articles/Boolean)_ Recursive
Determines whether the Caster object will search for Raycast points (``DmgPoint``s) from the whole object's descendants, rather then the object's direct children.

### ``[Read-Only]``() _[BasePart](https://developer.roblox.com/en-us/api-reference/class/BasePart)_ Object
Returns the object that the ``ClientCaster`` is raycasting from.

### ``[Read-Only]``() _[Player](https://developer.roblox.com/en-us/api-reference/class/Player)_ Owner
Returns the current [Player](https://developer.roblox.com/en-us/api-reference/class/Player) who is the owner of the caster, or [nil](https://developer.roblox.com/en-us/articles/Nil) in case of the server. The owner calculates intersections, and as such it's recommended to have the client calculate it to have less of a burden on the server.

### ``[Read-Only]``() _[Boolean](https://developer.roblox.com/en-us/articles/Boolean)_ Disabled
Returns whether the ``ClientCaster`` is disabled (not raycasting).

# Functions

### ``[Yielding]`` _[Number](https://github.com/PysephRBX/ClientCast/wiki/ClientCaster-API/#)_ GetPing()
If the ``ClientCaster`` object has a set ``Owner``, it will return the ping of that player by calculating delay between client-server. **NOTE** This is a yielding function, and it will yield until it get's the players ping.

### _[Void](https://developer.roblox.com/en-us/articles/Nil)_ StartDebug()
Starts the debug trails of the ``ClientCaster``.

### _[Void](https://developer.roblox.com/en-us/articles/Nil)_ DisableDebug()
Disables the debug trails of the ``ClientCaster``.

### _[Void](https://developer.roblox.com/en-us/articles/Nil)_ SetRecursive(_[Boolean](https://developer.roblox.com/en-us/articles/Boolean)_ Bool)
when set to ``true``, the ``ClientCaster``object will search for Raycast points (``DmgPoint``s) from the whole ``Object``'s descendants, rather then the ``Object``'s direct children. Useful for models and characters.

### _[Void](https://developer.roblox.com/en-us/articles/Nil)_ SetMaxPingExhaustion(_[Number](https://github.com/PysephRBX/ClientCast/wiki/ClientCaster-API/#)_ Time)
Determines how long the ``ClientCaster:GetPing()`` method can yield for before resuming, to protect against potential exploiting. Default exhaustion time is ``1``.

### _[Number](https://github.com/PysephRBX/ClientCast/wiki/ClientCaster-API/#)_ GetMaxPingExhaustion()
Returns how long the ``ClientCaster:GetPing()`` method can yield before resuming.


### _[Void](https://developer.roblox.com/en-us/articles/Nil)_ Debug(_[Boolean](https://developer.roblox.com/en-us/articles/Boolean)_ Bool)
Toggles debug mode of this ``ClientCaster``. This feature is light-weight but is not nonetheless not recommended for in-game use.

### _[Void](https://developer.roblox.com/en-us/articles/Nil)_ Destroy()
Destroys this ``ClientCaster`` object, efficiently cleaning up what's left using a [Maid](https://github.com/Quenty/NevermoreEngine/blob/version2/Modules/Shared/Events/Maid.lua).

### _[Void](https://developer.roblox.com/en-us/articles/Nil)_ Start()
Starts this ``ClientCaster`` object, starting to raycast for the hit detection.

### _[Void](https://developer.roblox.com/en-us/articles/Nil)_ Stop()
Stops this ``ClientCaster`` object, stopping raycasts for hit detection.

### _[Void](https://developer.roblox.com/en-us/articles/Nil)_ SetOwner(_[Player](https://developer.roblox.com/en-us/api-reference/class/Player)_ NewOwner)
Sets the given [Player](https://developer.roblox.com/en-us/api-reference/class/Player) as owner for this caster object.
When ``NewOwner`` is [nil](https://developer.roblox.com/en-us/articles/Nil), the server will be the owner instead of a [Player](https://developer.roblox.com/en-us/api-reference/class/Player).

### _[Void](https://developer.roblox.com/en-us/articles/Nil)_ GetOwner()
Returns the current [Player](https://developer.roblox.com/en-us/api-reference/class/Player) who is the owner of the caster, or [nil](https://developer.roblox.com/en-us/articles/Nil) in case of the server. The owner calculates intersections, and as such it's recommended to have the client calculate it to have less of a burden on the server.

### _[Void](https://developer.roblox.com/en-us/articles/Nil)_ EditRaycastParams(_[RaycastParams](https://developer.roblox.com/en-us/api-reference/datatype/RaycastParams)_ RaycastParameters)
Updates the ``ClientCaster``'s [RaycastParams](https://developer.roblox.com/en-us/api-reference/datatype/RaycastParams) property.

### _[BasePart](https://developer.roblox.com/en-us/api-reference/class/BasePart)_ GetObject()
Returns the object this ``ClientCaster`` is raycasting from.

### _[Void](https://developer.roblox.com/en-us/articles/Nil)_ SetObject(_[BasePart](https://developer.roblox.com/en-us/api-reference/class/BasePart)_ Object)
Sets this ``ClientCaster``'s object which it will raycast from to ``Object``.

# Events

### _[Signal](https://github.com/flareo/ClientCast/wiki/Signal)_ Collided(_[RaycastResult](https://developer.roblox.com/en-us/api-reference/datatype/RaycastResult)_)
Fires whenever any object intersects any one of the ``ClientCaster``'s rays.

### _[Signal](https://github.com/flareo/ClientCast/wiki/Signal)_ HumanoidCollided(_[RaycastResult](https://developer.roblox.com/en-us/api-reference/datatype/RaycastResult)_, _[Humanoid](https://developer.roblox.com/en-us/api-reference/class/Humanoid)_)
Fires whenever any of the ``ClientCaster``'s rays intersect with an object, whose parent has a [Humanoid](https://developer.roblox.com/en-us/api-reference/class/Humanoid) object.