<div align="center">

<img src="assets/exulus-mark.png" width="128" height="70" alt="Exulus">

# Exulus

A Ro Ghoul automation suite.

Version 0.3.62

</div>

<img src="assets/exulus-banner.png" alt="Exulus banner">

## What this is

Exulus handles the parts of Ro Ghoul you repeat the most: killing, looting, collecting, training, questing and finding a server that is actually worth sitting in. You set up the targets, the position and the skills once, then leave it running. A bar above the window keeps the current activity, kills, timer and server region on screen, so you can tell what it is doing without opening a tab.

## The builds

Two independent scripts. Running one does not load the other.

| Build | Tabs | What it covers |
|---|---|---|
| **Exulus** | 13 (+ Plugins) | The hub. Farm, Priorities, Smart farm, Smart farm configs, Combat, Roster, Bot farm, ESP, Stats, Objectives, Misc, Spins, Settings |
| **Exulus: Gyakusatsu** | 4 | The Gyakusatsu event. Farm toggle, hop, standing spots, skills, hearts, reports |

The lean hub is the one most people want. It allies every player in the server, so two Exulus users cannot kill each other. Before the window opens, the hub asks for a Panda key. The Gyakusatsu script has no key system and none of the hub tabs; it opens straight onto the event page.

The **Plugins** tab shows up after Settings when Aetheris v1.16.2 or newer is loaded. It fetches the Exulus community catalog. The main hub lists **Kajiri Spots**, **Kajiri UI Config** and **Infinite Yield**; the standalone Gyakusatsu script lists **Kajiri Gyakusatsu Spots**, **Kajiri Gyakusatsu UI Config** and **Infinite Yield**.

## What is new in 0.3.62

- **Spins tab:** live colours, Color Credits, Hearts, manual and auto spin, the DataLoss toggle, spin history and Hearts to Color Credits exchange.
- **Smart Farm waits:** the cheese wait counts only while you are on the spot and holds the full configured time before any re-aggro.
- **One boss at a time:** once the farm commits to a boss, a fresh spawn cannot take the fight away.
- **Server quality choice:** on a bad server you can hop to another server or rejoin the same one.
- **Stability:** pages close their connections and loops on teardown, and the farm loop yields every pass.
- **Safer cash-out:** the character walks to the quest giver and stays in reach before firing the remote.
- **Cleaner copy:** paragraphs and status lines across the hub were rewritten to read naturally.
- **Key system:** both hub builds ask for the Panda key before opening. Gyakusatsu does not use one.

## Features

### Farm

- Boss, NPC, reputation quest and objective farming. NPC kinds are Aogiri, Investigators, Humans and Ghouls. Pick bosses from a static list plus live spawns.
- Boss time limit, boss evade with learned wind-ups, block instead of dodge, separate NPC and Boss move sets with live cooldowns, and **Detect Moves**.
- Positioning presets: Behind, Front, Above, Below and Orbit, with distance, height, orbit speed and follow speed.
- **Consume Corpses** walks to the kill, clicks it and waits for the RC/EXP reward. Eto Yoshimura, Young Eto Yoshimura, Koutarou Amon and Kishou Arima corpses are never clicked and are airlifted off the map.
- **Camera Lock** keeps the camera on the target every frame.
- **Reputation quests:** follows the NPC kinds the active quest needs, turns in, replaces or accepts a quest between engagements, and cashes out only after reaching the quest giver.
- **Arima stages:** Both stages or Stage 1 only, with a live stage and weapon readout.
- **One boss engagement lock:** once a lure or fight starts on a boss, new spawns cannot interrupt it.

### Smart farm

- One-click lure: chases the boss, clicks until its health drops, pulls it to a saved cheese circle, waits at the cheese, then walks to a safe spot.
- Cheese and safe spots per boss, with more than one arena per boss. Guided spot editor, in-world editing with E, Tab and Enter, snap-to-spot dragging and height nudges.
- Copy or move spots between bosses, group picks, stacked-spot panels and live marker previews.
- **Wait at cheese:** counts only while you are actually on the spot. The pull holds the full configured time before any re-aggro, then re-aggroes while tries remain.
- Emergency reversal, aerial lure, safe walk speed, recorded routes, block instead of dodge.
- Failed-lure and no-damage fallback parks a boss by default. **Auto switch to Normal Farm** is off unless you turn it on.
- The top bar and Farm page always show the real active mode: **Smart Farm** or **Normal Farm**.

### Smart farm configs

- One JSON editor for every spot and route, a named config library with Load, Show, Overwrite and Delete, and an unsaved-change guard. The last loaded config is applied automatically on the next load.
- Import spots from installed plugins such as **Kajiri Spots**. Only spots and routes are stored here; everything else stays in the normal session save.

### Priorities

- Boss, Reputation target and NPC weights from 1 to 10. Higher weights get more turns, and an empty class does not save up credit while it has nothing to fight.

### Combat

- Auto Mask and Auto Arata keep your loadout up, with **Cycle Arata** on low stamina and its own stamina threshold.
- Retreat when low with Retreat Below % and Resume At %.
- Boss fail-safe after a configurable number of deaths.
- **Roster** tab: every fully trained trainer with an Equip / Unequip button for the three roster slots.

### Bot farm

- Hunter or Prey mode on saved spots. Prey holds a point and returns after a death; Hunter holds its platform, attacks players inside the radius and leashes during a chase.
- Live player table with distance, HP and state, plus **Focus** and **Ignore** buttons, an ignore list by name and a kill graph.

### ESP

- Box, tracer, health bar and text options, with NPCs and current target toggles. Off by default, so nothing downloads until you turn it on.
- Built on [Phasma](https://github.com/Saint0-0/Phasma).

### Stats

- Currency (Yen, RC, Reputation, Hearts), progress, lifetime totals, build and durability.
- Session kills split by Humans, Aogiri, Ghouls, Investigators and Bosses.
- Damage per second, EXP/min, RC/min and kills/min, with a warning when nothing has landed for 4 seconds.

### Objectives

- Reputation quest status, trainer list with **Auto train**, full objective list with **Auto claim**, do toggles, and visits to the CCG lab drawer shop, Yoshitoki and the heart exchange.
- **Hunt objective targets** makes the farm prefer the NPC kinds an open kill objective still needs.

### Misc

- **Redeem codes**, server hop (idle minutes, farming minutes or hop now) and admin detection with a watched ID list.
- **Server quality guard:** samples FPS, ping, memory and live NPCs while farming. On a bad server you can choose **Hop to another server** or **Rejoin this server**.

### Spins

- Live team, primary and secondary colours, Color Credits, Hearts and estimated spins left.
- Spin tiers: Standard 15, Choice 25, Choice x4 100, Choice x8 200. Manual spins handle Choice picks through a temporary dropdown.
- **Auto spin** with AND, OR and Any two same win modes, saved targets, a DataLoss preference and spin history.
- Exchange Hearts for Color Credits (8 Hearts per 10 credits) and optionally auto-rejoin via `queue_on_teleport` when credits run out.
- Works on both CCG and Ghoul.

### Settings

- Force respawn, Quick respawn, corpse collection options, focus point allocation, Discord webhook and reports, lifetime session tools.
- **Quiet combat VFX** is on by default: it disables Ro Ghoul's effect router, drops malformed effect packets and cleans up leaked HeavyBleed connections once a minute. **Reduce combat effects** hides particles, trails, beams, lights, highlights, decals and textures while on.
- Interface toggles, including the top activity bar.

### Gyakusatsu (separate script)

- Four tabs: **Gyakusatsu**, **Config**, **Settings** and **Hearts**.
- Finds a low-population server, keeps a checked-server list so it prefers fresh ones, and can hop after a kill or loss. Side picker for CCG or Ghoul, and the farm resumes on join.
- Long-range, Inside or Below stand modes, spot editor with in-world dragging, and spot configs.
- Its own Gyakusatsu moves set, camera lock, Mask and Arata automation, quick respawn, quiet combat VFX and the heart exchange.

## Requirements

- Ro Ghoul.
- An executor with `loadstring`, `readfile`, `writefile`, `isfile`, `isfolder` and `makefolder`.
- Aetheris is downloaded at load, so one of `game:HttpGet`, `request` or `http_request` needs to work.
- `request` (or `http_request`) if you want Discord webhooks for reports.
- `setclipboard` if you want the copy buttons to work. Everything else still runs without it.

The build is developed and tested on Real. Any executor that exposes the functions above should run it, but only Real has been through a full test here.

## Scripts

Paste the matching line into your executor and run it.

Boss, NPC, quest and objective farm:

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/Saint0-0/Exulus/main/dist/obfuscated/Exulus.luau"))()
```

Gyakusatsu farm:

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/Saint0-0/Exulus/main/dist/obfuscated/Exulus-Gyakusatsu.luau"))()
```

If you want it on every join, put the same line in your executor's autoexec folder. The script returns before it builds anything unless you are in Ro Ghoul (place id check), so it is safe to leave there while you play other games.

On the first run it creates a folder called `Exulus` in your executor workspace and writes its settings there. Nothing outside that folder is touched.

## Saved data

Everything lives in the `Exulus` folder in your executor workspace.

| File | Holds |
|---|---|
| `Exulus_session.json` | Hub settings, skill sets, saved spots, session counters and the DataLoss preference |
| `Exulus_smartfarm_configs.json` | Named smart farm spot sets |
| `Exulus_gya.json` | Event settings, stand mode, moves, spots, counters |
| `Exulus_gya_configs.json` | Named long range spot sets for the event |
| `Exulus_hop.json` | Gyakusatsu only: servers the event farm has hopped into recently |
| `Exulus_webhook.json` | Discord webhook settings |
| `Exulus_users.json` | Social build only: listed users and ranks |
| `Exulus_presence.json` | Social build only: presence endpoint and token |

Writes keep a `.bak` beside the original. A saved smart farm config this build cannot read is kept rather than dropped, so a save can never delete it.

## Good to know

- **It only runs in Ro Ghoul.** The place id is checked before anything else loads.
- **Everyone is allied.** The lean build and the event farm put every player in the server on the game's ally list, at load and for each new join. A player who is already an ally is never toggled off.
- **The hub uses a key; Gyakusatsu does not.** The key screen runs before the hub window opens, and closing it without a key stops the script.
- **The Plugins tab needs Aetheris v1.16.2 or newer.** Older releases skip it without an error.
- **Reports are optional.** Webhooks only send when you enable them and paste a URL.
- **Right Ctrl minimizes the window.**

## Support

Questions, bug reports and updates: **[discord.gg/yfvrXXaMSk](https://discord.gg/yfvrXXaMSk)**

When you report something, include what you were doing, the tab you were on and anything printed in the console.

## Disclaimer

Use at your own risk. Automating a game can get an account banned, and no script can promise otherwise. Exulus is not affiliated with Ro Ghoul or Roblox.
