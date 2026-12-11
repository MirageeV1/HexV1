# MirageHop hosted loader

<img src="./MirageHop-icon.png" width="96" height="96" alt="MirageHop selected icon">

Current development build: **0.4.1-dev**. Execute inside Bee Swarm Simulator using Real:

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/MirageeV1/HexV1/refs/heads/main/MirageHop.lua"))()
```

The Lua file is hosted here. Start the local service from the MirageHop project folder on your PC with **START MirageHop.cmd** before farming; GitHub does not run the account-coordination service. After a local update, use **STOP MirageHop.cmd**, then **START MirageHop.cmd**, and re-execute this loader on every account.

Includes independent Vicious/Sprout/Windy hunts, main/alt scouting, tween travel and recovery, loot ordering, observed inventory rewards, a compact stats overlay, session/all-time totals, optional Discord summaries and script/service version checks. Mondo and reusable planter settings are also available. Discord reporting starts disabled; enter a webhook in Rewards only if you want reports. No webhook URL or room key is embedded in the public script.

The redesigned interface adds a violet/graphite dashboard, twelve sliders with exact number entry, mouse/touch dragging, keyboard adjustment, page search, clear switch and dropdown states, reset confirmation, compact navigation, and reduced motion. Right Shift hides the menu; the floating M button or stats HUD reopens it. Automation settings lock while farming. The local package includes previews and 102 automated behavior checks, including 32 UI interaction checks.

Counters depend on readable inventory and target death signals. All-time totals mean MirageHop's saved tracking history, not the account's full lifetime. Gameplay, native UI rendering and actual Discord delivery still need live validation; no stinger/hour performance claim has been measured.

`MirageHop.version.json` contains the published script version, coordination protocol version and SHA256.

Selected branding: concept 08, the purple/cyan stinger M. It appears in the menu's home button, floating opener and stats-panel header. The UI PNG is embedded in the script and registered through Real's local custom-asset API; no separate image download is required for these UI locations. If the file/custom-asset APIs are unavailable, the controls retain their M fallback and Diagnostics shows the icon status. Optional Discord reports use the matching hosted avatar.

102 automated checks pass, including embedded PNG decoding/registration and all three UI branding slots. Native rendering in Real still needs a live check.
