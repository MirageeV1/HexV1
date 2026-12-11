# MirageHop 0.2

Development build of the Bee Swarm Simulator Lua script.

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/MirageeV1/HexV1/refs/heads/main/MirageHop.lua"))()
```

GitHub hosts the Lua file. The current build still requires the local MirageHop Node service at `http://127.0.0.1:24819` for account coordination, server search, and teleport continuation. Start it from your local MirageHop project using `npm start` or `Start-MirageHop.ps1`. This repository currently contains the hosted bundle and this note; the service remains in your local project.

The UI supports independent Vicious, Sprout, and Windy hunts, target priorities, hourly Mondo scheduling, planter presets, searchable filters, and main/alt account coordination. Use the same room key across your accounts.

The development build passes its automated checks. Live game behavior and performance still need validation in Real.
