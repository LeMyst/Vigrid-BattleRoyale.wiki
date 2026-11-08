# Mission files

A Battle Royale server runs an ordinary DayZ mission folder under `mpmissions\`, selected by `template` in `serverDZ.cfg`. The mod does the game mode itself. The mission supplies:
- the map;
- the Central Economy (loot, vehicles, infected);
- optional per-mission overrides of the mod's settings.

## Ready-made missions: BR-MissionFiles

[LeMyst/BR-MissionFiles](https://github.com/LeMyst/BR-MissionFiles) holds the missions the Vigrid servers use:

| Folder | Map | Notes |
|---|---|---|
| `Vanilla.ChernarusPlus` | ChernarusPlus | **The reference BR mission.** Curated loot table, vehicles boosted, persistence off |
| `Modded.ChernarusPlus` | ChernarusPlus | Variant with a modded loot table |
| `BattleRoyale.Namalsk` | Namalsk | Needs the Namalsk map mods |
| `BattleRoyale.Banov` | Banov | Needs the Banov map mod |
| `Vanilla.Anastara` | Anastara | Needs the Anastara map mod |
| `Offline.TakistanPlus`, `CommunityOffline.TakistanPlus` | TakistanPlus | Need the TakistanPlus map mods |
| `dayzOffline.chernarusplus` | ChernarusPlus | Bohemia's stock mission, kept as the baseline to diff against |

Copy the folder into the server's `mpmissions\` and set `template` to its folder name. The part after the dot (`ChernarusPlus`, `Namalsk`, …) is what selects the world.

Only `Vanilla.ChernarusPlus` gets the mod's defaults right without any extra files: the mod's built-in lobby position and village lists are ChernarusPlus ones. **Every other map needs at least a `spawns_settings.json` override**, or the lobby lands wherever those ChernarusPlus coordinates fall on that map, which is often the sea. See [Other maps & Expansion](Example-Other-Maps).

## What a mission must provide

- **A `CustomMission` that extends `MissionServer`, returned by `CreateCustomMission`.** Every stock and BR mission's `init.c` already does this. The mod hooks into `MissionServer` itself, so the mission's class needs nothing BR-specific.
- **A Central Economy** (`CreateHive()` in `main()`), so there is loot. The [in-place reset](In-Place-Reset) refuses to run on a mission without one.
- **Starting gear, if you want any beyond the lobby items.** When a character is created, the mod gives the lobby items from `lobby_settings.json` and then calls the mission's own `StartingEquipSetup`. The match loadout given at the drop comes from `general_settings.json` (`player_starting_clothes`, `player_starting_items`).

## What the BR missions change

Compared with Bohemia's stock `dayzOffline.chernarusplus`, `Vanilla.ChernarusPlus` changes these files:

| File | Change | Why |
|---|---|---|
| `db\economy.xml` | `save="0"` on every line; `vehicles load="0"`; `building`/`randoms` off | Every match starts from a fresh map: no persisted characters, no vehicles left where the last match ended |
| `db\types.xml` | A curated table of ~200 item types (stock has ~1800), high nominals, `restock 0` | A dense, fast-looting match rather than a survival economy |
| `db\events.xml` | Ground vehicles boosted heavily; heli crashes, convoys, police, trains, contaminated areas, seasonal events and the fruit/stone trajectories disabled | Vehicles to rotate between circles; nothing that clutters a short match |
| `db\globals.xml` | `LootDamageMax`/`LootDamageMin` `0.0`, `TimeLogin`/`TimeLogout` `5`, `RespawnLimit` 10, `RespawnTypes` 56 | Pristine loot, fast login/logout |
| `cfggameplay.json` | Movement timings set to `0.01`, `allowStaminaAffectInertia` off | Snappier movement |
| `cfgspawnabletypes.xml`, `cfgrandompresets.xml`, `cfglimitsdefinitionuser.xml` | Attachments and cargo matched to the curated loot table | |

### `CleanupLifetimeLimit`: raise it to 5000

In `db\globals.xml`, set `CleanupLifetimeLimit` to **5000** (stock: 50).

- It caps how many **expired** items the economy deletes per cleanup cycle (about every 50 s).
- It **is required** for the [in-place reset](In-Place-Reset): at 50, draining the old loot takes over an hour; at 5000, 93% is gone in about 3 minutes.
- On a server that restarts between matches it does no harm. During a match it only affects items whose lifetime has already run out, such as ruined items and dead infected.

**Leave `RespawnLimit` and `RespawnTypes` alone for loot purposes.** Raising them did not make the loot refill any faster. Loot must never refill during a match, because players could no longer tell a building has already been looted.

## The `Vigrid-BattleRoyale\` override folder

Any of the mod's settings files (except `server_settings.json` and `leaderboard_settings.json`) can be overridden per mission. Create `mpmissions\<mission>\Vigrid-BattleRoyale\` and put a JSON file there with **only the keys you want to change**:

```
mpmissions\Vanilla.ChernarusPlus\
├── init.c
├── db\…
└── Vigrid-BattleRoyale\
    ├── spawns_settings.json   ← lobby position, spawn villages
    ├── zone_settings.json     ← circle sizes for this map
    └── pois_settings.json     ← town resolution for this map
```

Since a mission is tied to one map, this is how a server that rotates maps keeps per-map values apart. How overrides merge, and which keys are locked, is explained in [Configuration overview](Configuration-Overview#mission-overrides).

The mod also writes a cache here, `scan_cache.json`, holding the town positions and the building census for this map. It is safe to delete; it is rebuilt at the next boot.

## The `expansion\` folder

Some BR missions carry an `expansion\` folder (airdrop missions, map and safe-zone settings). It only matters when DayZ Expansion modules that read it are loaded. See [Other maps & Expansion](Example-Other-Maps#running-alongside-dayz-expansion).

## Tuning loot for another map

Rescaling a loot table to a map's real capacity is its own job. The rough rule: if the summed `nominal` values ask for far more items than the map has loot points, the economy never reaches its targets and spawns unevenly. Start from the BR mission closest to your map and adjust `types.xml` from there.
