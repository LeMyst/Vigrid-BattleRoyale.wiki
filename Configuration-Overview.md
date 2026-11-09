# Configuration overview

Battle Royale is configured through JSON files the server writes on its first boot. This page explains where they are, how they load, and how a mission overrides them. Each file has its own reference page.

## The files

In the server's profile folder (`-profiles=`), under `Vigrid-BattleRoyale\`:

| File | What it controls | Mission override |
|---|---|---|
| [`general_settings.json`](General-Settings) | Admins, the match loadout, warm-up length, spectating, airdrops | yes (except `admins_steamid64`) |
| [`lobby_settings.json`](Lobby-Settings) | When a match starts, forced team size, spawn selection, lobby items, lobby chickens | yes |
| [`zone_settings.json`](Zone-Settings) | Circle count, sizes, timers and damage, the endgame, hot zones | yes |
| [`voice_settings.json`](Voice-Settings) | Party-only voice before the drop, the "who is speaking" list | yes |
| [`spawns_settings.json`](Spawns-Settings) | Lobby position, automatic spawn placement | yes |
| [`pois_settings.json`](POIs-Settings) | Town positions used for spawns and the final circle | yes |
| [`server_settings.json`](Server-Settings) | Vigrid API, autolock, lock file, Steam name lookup, in-place reset | **no** |
| [`leaderboard_settings.json`](Leaderboard-Settings) | Scoring and leaderboard retention | **no** |

The bundled addons keep their own folders, also in the profile, with **no mission override**:

| File | Page |
|---|---|
| `Vigrid-Party\party_settings.json` | [Party settings](Party-Settings) |
| `Vigrid-Map\map_settings.json` | [Map & kill feed settings](Addon-Settings#map_settingsjson) |
| `KillFeed\killfeed_settings.json` | [Map & kill feed settings](Addon-Settings#killfeed_settingsjson) |

A few switches live in `serverDZ.cfg` instead: log levels and some addon toggles. See [serverDZ.cfg](ServerDZ-cfg).

## How the files load

At every boot, for each file in `Vigrid-BattleRoyale\`:

1. **No file yet:** the defaults are written. This is how you get a complete file to edit: boot once, stop, edit.
2. **File present:** it is read, migrated if it comes from an older version (the `version` key), then **written back**. Keys added by a newer mod version appear in your file with their defaults.
3. **Mission file present** (`mpmissions\<mission>\Vigrid-BattleRoyale\<same name>`): it is read on top. See below.
4. **Validation:** out-of-range values are clamped **in memory only**. Your file keeps what you wrote, and the server log says what it used instead.

Things that follow from this:

- **Edits need a restart.** Files are read once per process. On a default server, the next match is the next restart.
- ⚠️ **A syntax error no longer overwrites your file, except `zone_settings.json` and `pois_settings.json`.** A profile file that is not valid JSON is left untouched: the server logs `COULD NOT PARSE <file>` as a warning and runs that boot on built-in defaults. If it is `leaderboard_settings.json`, the ladder keeps its season instead of being retired. For those two files, the error is logged, the file is not loaded, and step 2's write-back replaces it with the values in memory, which are usually the defaults. Keep a copy before editing, and check your JSON with a validator.
- **The game writes `true`/`false` as `1`/`0`.** Use the same in your files. Positions are `[x, y, z]` arrays, where `y` (height) is usually `0` and recomputed from the terrain.
- **Write the JSON without comments.** Explanations of each key are on the reference pages.

## Mission overrides

A file in `mpmissions\<mission>\Vigrid-BattleRoyale\` overrides the profile file of the same name. Overrides are meant for what belongs to a map: lobby position, circle sizes, town lists. **Only the keys present in the mission file change**; everything else keeps the profile's value.

Example: `mpmissions\Vanilla.ChernarusPlus\Vigrid-BattleRoyale\spawns_settings.json`

```json
{
  "spawn_point": [14829.2, 0.0, 14572.3],
  "radius": 50.0
}
```

This moves only the lobby. Every other key in `spawns_settings.json` comes from the profile.

Rules:

- **A list in the mission file replaces the whole list**; it is not merged item by item. A list you leave out of the mission file keeps the profile's value.
- **An empty list (`[]`) in a mission file counts as "left out"**: the profile's list is kept. To really empty a list, empty it in the profile file.
- **`admins_steamid64` cannot be overridden.** A mission pack can never make anyone an admin; only the profile's `general_settings.json` can.
- **`server_settings.json` and `leaderboard_settings.json` have no mission override.** Credentials and scoring belong to the server, not to a mission.
- **Mission files are never written by the server.** Only the profile files are re-saved.

A server that rotates maps keeps the shared policy (admins, lobby gates, loadouts) in the profile, and only per-map geometry in each mission. See [Other maps & Expansion](Example-Other-Maps).

## Other files the server writes

| File | Folder | What it is |
|---|---|---|
| `leaderboard.json` (+ `.bak`) | profile `Vigrid-BattleRoyale\` | The leaderboard. Delete it to reset the ladder. Changing `season` archives it as `leaderboard_s<N>.json` |
| `last_match.json` (+ `.bak`) | profile `Vigrid-BattleRoyale\` | The previous match's results, shown in the lobby and on F4 |
| `steam_names.json` | profile `Vigrid-BattleRoyale\` | Cached Steam names (with `enable_steam_name_lookup`) |
| `server_lock.txt` | profile `Vigrid-BattleRoyale\` | The lock file read by the [native hooks](Native-Hooks) |
| `parties.json` | profile `Vigrid-Party\` | Parties, kept across restarts |
| `scan_cache.json` | mission `Vigrid-BattleRoyale\` | Town positions and building census for the map. Safe to delete; rebuilt at boot |

## Where to go next

- Reference pages: [general](General-Settings) · [lobby](Lobby-Settings) · [zone](Zone-Settings) · [voice](Voice-Settings) · [spawns](Spawns-Settings) · [pois](POIs-Settings) · [server](Server-Settings) · [leaderboard](Leaderboard-Settings) · [party](Party-Settings) · [map & kill feed](Addon-Settings)
- Complete setups to copy: [Classic solo](Example-Classic-Solo) · [Duos & squads](Example-Duos-and-Squads) · [Quick match](Example-Quick-Match) · [Other maps & Expansion](Example-Other-Maps)
