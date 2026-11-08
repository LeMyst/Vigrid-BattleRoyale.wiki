# In-place reset

**Off by default. Present on `main` since commit `78a5850` (2026-11-08); older Workshop builds do not have it.**

Normally the server process exits at the end of every match and your restart loop starts the next one ([Match lifecycle](Match-Lifecycle)). With `in_place_reset` on, the same process starts the next match instead:
- the old loot is expired and the map is refilled;
- the match is rebuilt with new circles and new weather;
- the lobby reopens within a second.

Players can stay connected from one match to the next.

**If anything goes wrong, the server restarts exactly as it did before**, so the restart loop is still required.

## Requirements

| Requirement | Why |
|---|---|
| The [dzhooks](Native-Hooks) library built with **`scriptdefine` and `ce_refill`** (serverkit `7c13ada` or later), and **`DZHOOK_CE_REFILL=1`** in the server's environment | The hook refills the loot. Script alone cannot. Without it, the mod logs `requested but OFF: the dzhooks ce_refill module is not loaded` at boot and restarts between matches as usual |
| **`CleanupLifetimeLimit` 5000** in the mission's `db\globals.xml` | At the stock 50, the old loot takes over an hour to drain. See [Mission files](Mission-Files#cleanuplifetimelimit-raise-it-to-5000) |
| **`use_autolock` off** in `server_settings.json` | The autolock webhook has no unlock, so the lobby could never reopen |
| A mission with a Central Economy | There is no loot to refill otherwise |

## Settings (`server_settings.json`)

| Key | Default | Effect |
|---|---|---|
| `in_place_reset` | `false` | Turns the feature on |
| `in_place_reset_kick_all` | `false` | `false`: players still connected at match end stay, and get a fresh lobby body. `true`: everyone is disconnected and the lobby reopens empty, which lets players waiting for a slot on a full server get one |
| `in_place_reset_keep_dead_players` | `false` | `false`: the death screen still returns dead players to the main menu after 15 s, which keeps the player count (and the server's load) down during the match. `true`: the death screen and the spectator camera wait for the next match instead. Ignored with `kick_all` |
| `in_place_reset_max_matches` | `10` | Restart the process anyway after this many in-place matches. A full restart reloads the settings files and clears anything a reset cannot. `0` = never |
| `in_place_reset_drain_seconds` | `200` | Seconds between expiring the old loot and refilling the map. The refill also runs, at the latest, when the start countdown begins |

```json
{
  "in_place_reset": 1,
  "in_place_reset_kick_all": 0,
  "in_place_reset_keep_dead_players": 1,
  "in_place_reset_max_matches": 10,
  "in_place_reset_drain_seconds": 200
}
```

**These keys go in the profile's `server_settings.json`.** That file has no mission override, and like every settings file it is only read at a full restart.

## What happens at the end of a match

1. The win screen (15 s) and the restart state save the leaderboard and `last_match.json`.
2. Every Central Economy item is expired, and the drain starts. With `kick_all`, everyone is disconnected after a short notice.
3. The win and lobby chickens and every player corpse are deleted. The match is rebuilt: new match id, new circles, new weather; the server unlocks and the lobby opens. Every connected player gets a fresh lobby body.
4. `drain_seconds` later, still in the lobby, the map is refilled in four steps one second apart. Each step freezes the server for about 1 s on retail.
5. When the countdown starts, the refill runs once more and fills whatever the drain removed after the first pass. Any step still pending runs before the teleport.

Vehicles, infected and animals are not touched by the reset.

## Things to know

- **Settings changes need a full restart.** `in_place_reset_max_matches` guarantees one periodically.
- **The economy idles with nobody connected.** After 60 s the economy goes idle and the drain stops, so in `kick_all` mode the drain only resumes once somebody reconnects. The refill still works.
- **Nothing within 100 m of a player is expired or refilled** (`CleanupAvoidance` / `LootSpawnAvoidance`). Players are in the lobby during a reset, so this only affects the lobby.
- **`zone_generation_seed`** set to a fixed value replays the same circles every match, as it does every boot.
- **Uptime grows** across in-place matches. `in_place_reset_max_matches` keeps it bounded.

## Logs

Look for `[DayZ-BattleRoyale][InPlace]` lines in the server's `script_*.log`. They are printed whatever the log level. At boot you see either `enabled: the next match starts in this process` or `requested but OFF: <reason>`. A refused reset says why, for example `restarting the process: in_place_reset_max_matches (10) reached`, or a `FAILED ... Restarting the process` after a refill error.
