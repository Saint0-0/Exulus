<div align="center">

<img src="assets/exulus-mark.png" width="128" height="70" alt="Exulus">

# Exulus

A Ro Ghoul automation suite.

Version 0.3.60

</div>

<img src="assets/exulus-banner.png" alt="Exulus banner">

## What this is

Exulus handles the parts of Ro Ghoul you repeat the most: killing, looting, collecting, training, questing and finding a server that is actually worth sitting in. You set up the targets, the position and the skills once, then leave it running. A bar above the window keeps the current activity, the kills, the timer and the server region on screen, so you can tell what it is doing without opening a tab.

## The builds

Two scripts in this release. They are independent, so using one does not load the other..

| Build | Tabs | What it covers |
|---|---|---|
| **Exulus** | 12 | The base map. Farm, priorities, smart farm, smart farm configs, combat, roster, bot farm, ESP, stats, objectives, misc, settings |
| **Exulus: Gyakusatsu** | 4 | The Gyakusatsu event: farm toggle, hop, standing spots, skills, hearts, reports |

The lean build is the one most people want. It allies every player in the server, so two Exulus users cant kill each other

## Requirements

- Ro Ghoul.
- An executor with `loadstring`, `readfile`, `writefile`, `isfile`, `isfolder` and `makefolder`.
- Aetheris is downloaded at load, so one of `game:HttpGet`, `request` or `http_request` must work.
- `request` (or `http_request`) if you want Discord reports via webhooks and shiet.
- `setclipboard` if you want the copy buttons to work. Everything else still runs without it.

The build is developed and tested on Real. Any executor that exposes the functions above should run it, but only Real has been through a full test here.

## Scripts

Paste the matching line into your executor and run it.

Boss, NPC, Quest, Objective farm:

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
| `Exulus_session.json` | Farm settings, skill sets, saved spots, session counters |
| `Exulus_smartfarm_configs.json` | Named smart farm spot sets |
| `Exulus_gya.json` | Event settings, stand mode, moves, spots, counters |
| `Exulus_gya_configs.json` | Named long range spot sets for the event |
| `Exulus_webhook.json` | Discord webhook settings |
| `Exulus_users.json` | Social build only: listed users and ranks |
| `Exulus_presence.json` | Social build only: presence endpoint and token |

Writes keep a `.bak` beside the original. A saved smart farm config this build cannot read is kept rather than dropped, so a save can never delete it.

## Good to know

- **It only runs in Ro Ghoul.** The place id is checked before anything else loads.
- **Everyone is allied.** The lean build and the event farm put every player in the server on the game's ally list, at load and for each new join. A player who is already an ally is never toggled off.
- **Reports are optional.** Webhooks only send when you enable them and paste a URL.

## Support

Questions, bug reports and updates: **[discord.gg/yfvrXXaMSk](https://discord.gg/yfvrXXaMSk)**

When you report something, include what you were doing, the tab you were on and anything printed in the console.

## Disclaimer

Use at your own risk. Automating a game can get an account banned, and no script can promise otherwise. Exulus is not affiliated with Ro Ghoul or Roblox.
