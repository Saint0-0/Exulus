<div align="center">

<img src="assets/exulus-mark.png" width="128" height="70" alt="Exulus">

# Exulus

A Ro Ghoul automation suite.

![Version 0.3.62](https://img.shields.io/badge/version-0.3.62-blue?style=flat-square)
[![Key system: Platoboost](https://img.shields.io/badge/key-Platoboost-7c3aed?style=flat-square)](#key-system)
[![Discord](https://img.shields.io/badge/Discord-join-5865F2?style=flat-square&logo=discord&logoColor=white)](https://discord.gg/yfvrXXaMSk)

[![Load Exulus hub](https://img.shields.io/badge/Exulus-Load%20hub-2f81f7?style=for-the-badge)](https://raw.githubusercontent.com/Saint0-0/Exulus/main/dist/obfuscated/Exulus.luau)
[![Load Exulus Gyakusatsu](https://img.shields.io/badge/Exulus%20Gyakusatsu-Load-8957e5?style=for-the-badge)](https://raw.githubusercontent.com/Saint0-0/Exulus/main/dist/obfuscated/Exulus-Gyakusatsu.luau)
[![Join the Discord](https://img.shields.io/badge/Discord-Join-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/yfvrXXaMSk)

</div>

## Loadstrings

Paste the matching line into your executor and run it.

**Exulus hub** | boss, NPC, quest and objective farm

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/Saint0-0/Exulus/main/dist/obfuscated/Exulus.luau"))()
```

**Exulus: Gyakusatsu** | Gyakusatsu Farm

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/Saint0-0/Exulus/main/dist/obfuscated/Exulus-Gyakusatsu.luau"))()
```

Put the same line in your executor's autoexec folder if you want it on every join. Both scripts return early unless you're in Ro Ghoul, so they're safe to leave there while you play other games.

## What you get

| Build | Tabs | What it does |
|---|---|---|
| **Exulus** | 13 (+ Plugins) | The main hub: Farm, Priorities, Smart farm, Smart farm configs, Combat, Roster, Bot farm, ESP, Stats, Objectives, Misc, Spins, Settings |
| **Exulus: Gyakusatsu** | 5 (+ Plugins) | The Gyakusatsu event: Gyakusatsu, Combat, Spots, Settings, Hearts |

The hub covers boss, NPC, reputation quest and objective farming, smart farming with saved cheese and safe spots, Spins, auto Mask and Arata, Roster, bot farm, ESP, stats, server hopping and Discord reports. Gyakusatsu is a separate script with its own farm, spots, moves, Finder mode and reports.

The **Plugins** tab shows up when your Aetheris build has the Plugins page (v1.16.2 or newer for the hub). The hub lists **Kajiri Spots**, **Kajiri UI Config** and **Infinite Yield**; Gyakusatsu lists **Kajiri Gyakusatsu Spots**, **Kajiri Gyakusatsu UI Config** and **Infinite Yield**.

## Key system

Both scripts ask for the same key before the window opens (the key in my discord works on both scripts). Press **Discord card** on the key screen if you wanna join the server. Once entered, the saved key works across both scripts.

Panda keys are no longer used, so old saved Panda keys won't work. Grab a Platoboost key instead from my discord server (There isn't an actual key system you have to go through, I upload keys for free in my server).

## Gyakusatsu first run

With no saved `Exulus_gya.json`, Gyakusatsu opens its key screen and window on your current server with the farm off, so you can set things up before any hopping. Once settings are saved, later launches check the server and hop before the window opens when Gyakusatsu isn't there. If the farm was on last time, it comes back on when the window loads.

## Highlights

- **Spins tab:** live colours, Color Credits, Hearts, manual and auto spin, spin history and Hearts to Color Credits exchange.
- **Smart Farm waits:** the cheese wait only counts while you're on the spot and holds the full configured time before any re-aggro.
- **One boss at a time:** once the farm commits to a boss, a fresh spawn can't pull it away.
- **Server quality choice:** on a bad server you can hop to another server or rejoin the same one.
- **Safer cash-out:** the character walks to the quest giver and stays in reach before firing the remote.
- **Cleaner teardown:** pages close their connections and loops on teardown, and the farm loop yields every pass.

## Requirements

- Ro Ghoul.
- An executor with `loadstring`, `readfile`, `writefile`, `isfile`, `isfolder` and `makefolder`.
- One of `game:HttpGet`, `request` or `http_request` working, so Aetheris can download at load.
- `request` or `http_request` for Discord webhooks, if you use them.
- `setclipboard` for the copy buttons. Everything else still runs without it.

The build is developed and tested on Real. Other executors should work if they expose those functions, but only Real has had a full test pass.

## Saved data

All Exulus files are in the `Exulus` folder in your executor workspace.

| File | Holds |
|---|---|
| `Exulus_session.json` | Hub settings, skill sets, saved spots, session counters and the DataLoss preference |
| `Exulus_smartfarm_configs.json` | Named smart farm spot sets |
| `Exulus_hop.json` | Hub only: servers recently hopped into |
| `Exulus_gya.json` | Gyakusatsu settings, stand mode, moves, spots and counters |
| `Exulus_gya_configs.json` | Named Gyakusatsu spot sets |
| `Exulus_gya_servers.json` | Gyakusatsu server memory and respawn timers |
| `Exulus_webhook.json` | Discord webhook settings |

Writes keep a `.bak` beside the original. A saved smart farm config this build can't read is kept rather than dropped, so a save never deletes it.

## Good to know

- **Everyone is allied.** Both scripts put every player in the server on the game's ally list at load and for each new join. An existing ally is never toggled off.
- **Reports are optional.** Webhooks only send when you turn them on and paste a URL.
- **Right Ctrl** minimizes and restores the window.

## Support

Questions, bug reports and updates: **[discord.gg/yfvrXXaMSk](https://discord.gg/yfvrXXaMSk)**

When you report something, include what you were doing, the tab you were on and anything printed in the console.

## Disclaimer

Use at your own risk. Automating a game can get an account banned, and no script can promise otherwise. Exulus is not affiliated with Ro Ghoul or Roblox.
