# API Introduction
To get started with using the api, first import it:
```lua
local repository = "cheatmine/lpi"
local LPI = loadstring(game:HttpGet("https://github.com/"..repository.."/raw/refs/heads/main/API.lua"))()
```
To use any of it's functions, just index the corresponding service and call a method:
```lua
-- Example: Kills a player
LPI.BTools.GrabBTools()
LPI.BTools.Init()
LPI.BTools.Kill(workspace.FoxBin)
```
If you want more details on how to use the API, go to the next page. (API Usage)