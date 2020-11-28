# Properties

### [[Read-Only]]() _[RaycastParams](https://developer.roblox.com/en-us/api-reference/datatype/RaycastParams)_ RaycastParams
Returns the ClientCaster's set [RaycastParams](https://developer.roblox.com/en-us/api-reference/datatype/RaycastParams).

### [[Editable]]() _[Boolean](https://developer.roblox.com/en-us/articles/Boolean)_ Debug
Returns whether the ClientCaster object has debug mode enabled, visualizing the ClientCaster's rays.

### [[Editable]]() _[BasePart](https://developer.roblox.com/en-us/api-reference/class/BasePart)_ Object
Returns the object that the ClientCaster is raycasting from.

### [[Read-Only]]() _[Player](https://developer.roblox.com/en-us/api-reference/class/Player)_ Owner
Returns the current [Player](https://developer.roblox.com/en-us/api-reference/class/Player) who is the owner of the caster, or [nil](https://developer.roblox.com/en-us/articles/Nil) in case of the server. The owner calculates intersections, and as such it's recommended to have the client calculate it to have less of a burden on the server.

# Functions

### _[Void](https://developer.roblox.com/en-us/articles/Nil)_ Debug(_[Boolean](https://developer.roblox.com/en-us/articles/Boolean)_ Bool)
Toggles debug mode of a specific ClientCaster. This feature is light-weight but is not nonetheless not recommended for in-game use.

### _[Void](https://developer.roblox.com/en-us/articles/Nil)_ Destroy()
Destroys the ClientCaster object, efficiently cleaning up what's left using a [Maid](https://github.com/Quenty/NevermoreEngine/blob/version2/Modules/Shared/Events/Maid.lua).

### _[Void](https://developer.roblox.com/en-us/articles/Nil)_ Initialize()
Initializes the ClientCaster object, starting to raycast for the hit detection.

### _[Void](https://developer.roblox.com/en-us/articles/Nil)_ Stop()
Stops the ClientCaster object, making it no longer raycast for hit detection.

### _[Void](https://developer.roblox.com/en-us/articles/Nil)_ SetOwner(_[Player](https://developer.roblox.com/en-us/api-reference/class/Player)_ NewOwner)
Sets the given [Player](https://developer.roblox.com/en-us/api-reference/class/Player) as owner for this caster object.
When ``NewOwner`` is [nil](https://developer.roblox.com/en-us/articles/Nil), the server will be the owner instead of a [Player](https://developer.roblox.com/en-us/api-reference/class/Player).

### _[Void](https://developer.roblox.com/en-us/articles/Nil)_ GetOwner()
Returns the current [Player](https://developer.roblox.com/en-us/api-reference/class/Player) who is the owner of this ClientCaster, or [nil](https://developer.roblox.com/en-us/articles/Nil) in case of the server.

### _[Void](https://developer.roblox.com/en-us/articles/Nil)_ EditRaycastParams(_[RaycastParams](https://developer.roblox.com/en-us/api-reference/datatype/RaycastParams)_ RaycastParameters)
Updates the ClientCaster's [RaycastParams](https://developer.roblox.com/en-us/api-reference/datatype/RaycastParams) property.

# Events

### _[Signal](https://developer.roblox.com/en-us/articles/Nil)_ Collided(_[RaycastResult](https://developer.roblox.com/en-us/api-reference/datatype/RaycastResult)_)
Fires whenever any object intersects any one of the ClientCaster's rays.

### _[Signal](https://developer.roblox.com/en-us/articles/Nil)_ HumanoidCollided(_[RaycastResult](https://developer.roblox.com/en-us/api-reference/datatype/RaycastResult)_, _[Humanoid](https://developer.roblox.com/en-us/api-reference/class/Humanoid)_)
Fires whenever any of the ClientCaster's rays intersect with an object, whose parent has a _[Humanoid](https://developer.roblox.com/en-us/api-reference/class/Humanoid)_ object.