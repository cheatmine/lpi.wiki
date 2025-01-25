# Importing
The correct way of importing the API is to get the source, load it and execute it, outputting the result to a variable.
It is also recommended to make a different variable for the repository, in case if you want to use a different, custom API.
```lua
local repository = "cheatmine/lpi"
local LPI = loadstring(game:HttpGet("https://github.com/"..repository.."/raw/refs/heads/main", false), "API")()
```

# API
The API is divided into multiple segments, each responsible for own actions. Such as BTools: responsible for deleting, copying and moving parts.
## BTools API
This category is capable of destroying any instance, removing parts, copying parts, and miscellaneous stuff related to editing the workspace.
### Init()
`🔵 Method`
```lua
LPI.BTools.Init()
```
Initializes the regular BTools into the environment. Note that the first time of running this function, you need to have regular BTools in your inventory. This persists even after you respawn, rejoin, since the tools are stored in a safe place apart from your character.

Not all functions require BTools to be initialized, some that do will be marked with a `⛏️ BTools` tag, other functions may require `🛡️ F3X`, and that cannot be initialized. You need to have F3X equipped or in your inventory for these functions to work. F3X functions tend to be more powerful than BTools functions.

Correct usage:
```lua
LPI.Workspace.GrabBTools()
LPI.BTools.Init()
```

### DestroyPart()
`🔵 Method` `⛏️ BTools`
```lua
LPI.BTools.DestroyPart(part: BasePart)
```
Moves the part to NaN coordinates, so it is effectively destroyed. Works with any BasePart.

### DestroyInstances()
`🔵 Method` `🛡️ F3X`
```lua
LPI.BTools.DestroyInstances(instances: {Instance})
```
Destroys all instances from the provided table.

### DestroyInstance()
`🔵 Method` `🛡️ F3X`
```lua
LPI.BTools.DestroyInstance(instance: Instance)
```
Destroys only one instance, which is the argument. Is an alias of BTools.DestroyInstances({instance}).

### ClonePart()
`🔵 Method` `⛏️ BTools`
```lua
LPI.BTools.ClonePart(part: BasePart)
```
Clones any BasePart, is not capable of cloning regular instances.

### Kill()
`🔵 Method` `⛏️ BTools`
```lua
LPI.BTools.Kill(character: Model)
```
Instantly kills any provided player or NPC. Argument has to be their character. Bypasses forcefield and infinite health.

### PlaySound()
`🔵 Method` `⛏️ BTools`
```lua
LPI.BTools.PlaySound(origin: BasePart, soundid: number)
```
Plays a sound from the ID. Currently does not work.

## Workspace API
Contains all functions related to get key parts from workspace, such as BTools dispenser. Also is capable of directly giving F3X/BTools, and changing your character's size.

### GetDispensers()
`🔵 Method`
```lua
LPI.Workspace.GetDispensers(): {F3X: Model, BTools: Model}
```
Gets and returns a table with F3X and BTools dispenser models. Keep in mind that dispensers will become invalid when they are regenerated.

### GetF3XDispenser()
`🔵 Method`
```lua
LPI.Workspace.GetF3XDispenser(): Model
```
Gets and returns only the F3X Dispenser. Is an alias of Workspace.GetDispensers().F3X

### GetBToolsDispenser()
`🔵 Method`
```lua
LPI.Workspace.GetBToolsDispenser(): Model
```
Gets and returns only the BTools Dispenser. Is an alias of Workspace.GetDispensers().BTools

### GrabF3X()
`🔵 Method`
```lua
LPI.Workspace.GrabF3X()
```
Immediately gets the F3X tool from the dispenser. 

### GrabBTools()
`🔵 Method`
```lua
LPI.Workspace.GrabBTools()
```
Immediately gets the BTools tool from the dispenser.

### ChangeCharacterSize()
`🔵 Method`
```lua
LPI.Workspace.ChangeCharacterSize("Big" | "Default" | "Small")
```
Changes your character size to default, small or big. Only works if the following parts exist in workspace.