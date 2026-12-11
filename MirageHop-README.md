# MirageHop hosted loader

Current development build: **0.4.0-dev**. Execute inside Bee Swarm Simulator using Real:

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/MirageeV1/HexV1/refs/heads/main/MirageHop.lua"))()
```

The Lua file is hosted here. Start the local service from the MirageHop project folder on your PC with **START MirageHop.cmd** before farming; GitHub does not run the account-coordination service. After a local update, use **STOP MirageHop.cmd**, then **START MirageHop.cmd**, and re-execute this loader on every account.

Includes independent Vicious/Sprout/Windy hunts, main/alt scouting, tween travel and recovery, loot ordering, observed inventory rewards, a compact stats overlay, session/all-time totals, optional Discord summaries and script/service version checks. Mondo and reusable planter settings are also available. Discord reporting starts disabled; enter a webhook in Rewards only if you want reports. No webhook URL or room key is embedded in the public script.

The redesigned interface adds a violet/graphite dashboard, twelve sliders with exact number entry, mouse/touch dragging, keyboard adjustment, page search, clear switch and dropdown states, reset confirmation, compact navigation, and reduced motion. Right Shift hides the menu; the floating M button or stats HUD reopens it. Automation settings lock while farming. The local package includes previews and 97 automated behavior checks, including 30 UI interaction checks.

Counters depend on readable inventory and target death signals. All-time totals mean MirageHop's saved tracking history, not the account's full lifetime. Gameplay, native UI rendering and actual Discord delivery still need live validation; no stinger/hour performance claim has been measured.

`MirageHop.version.json` contains the published script version, coordination protocol version and SHA256.
